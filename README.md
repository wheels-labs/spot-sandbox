# spot-sandbox

A plain Linux machine, to try anything: Ubuntu 26.04 on a network of its own. It can reach the
internet, and nothing else at home. It runs as a VM or as a container:

| | VM (`--on kvm`) | Container (`--on podman`) |
|---|---|---|
| Size | 2 CPUs, 2 GiB of memory | 1 CPU, 512 MiB of memory |
| You are | `wheels`, with `sudo` | `root`, in the container only |
| Use it for | anything, also what you don't trust | quick tries; it's kept apart less than a VM |

```bash
wheels spot start sandbox        # a session called sandbox-00, ready in about 20 seconds
wheels spot shell sandbox-00     # you're in; sudo works
wheels spot pause sandbox-00     # frees the memory; start brings it back
wheels spot destroy sandbox-00

wheels spot start sandbox --on podman # the same as a container
```

Its subnet is public where the VPC can have one: on a server with public subnets on, with
`--vpc default` or a VPC made with `--public`. An Elastic IP then puts it on your home network:

```bash
wheels spot start sandbox --name demo --vpc default
wheels spot public-ip add demo main     # and `remove` takes it back
```

Anywhere else the subnet is private, and `spot start` says so. This needs wheels v0.7.0.

Give a session a name with `--name demo`. See [wheels](https://github.com/wheels-labs/wheels)
for how to set it up.

[`spot.yaml`](spot.yaml) says what the spot is made of. Check it with `wheels spot check .`
