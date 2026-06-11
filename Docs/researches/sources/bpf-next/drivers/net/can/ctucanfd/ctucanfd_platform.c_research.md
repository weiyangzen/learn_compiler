# Research: sources/bpf-next/drivers/net/can/ctucanfd/ctucanfd_platform.c

Source group: `group-002355-1b17ace6d631`
Grouped report: `Docs/researches/groups/group-002355-1b17ace6d631_research.md`

## `sources/bpf-next/drivers/net/can/ctucanfd/ctucanfd_platform.c`
Platform-bus frontend for CTU CAN FD. `ctucan_platform_probe()` obtains the MMIO resource and IRQ, fixes `ntxbufs = 4`, and delegates almost everything to `ctucan_probe_common()` with PM runtime enabled. Integration is straightforward: OF matching uses `ctu,ctucanfd-2` and `ctu,ctucanfd`, and removal unregisters the CAN device, disables PM runtime, drops NAPI, and frees the candev. Study note: this file is intentionally thin; nearly all behavior is in the shared base.
