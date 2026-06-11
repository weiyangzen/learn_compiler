# Research: sources/bpf-next/tools/testing/selftests/net/bpf_offload.py

Source group: `group-004639-514618ee4fb8`
Grouped report: `Docs/researches/groups/group-004639-514618ee4fb8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/bpf_offload.py`
Large Python integration suite for BPF offload using `netdevsim`, `bpftool`, `ip`, `tc`, and debugfs. Important symbols are the command wrappers, `DebugfsDir`, `BpfNetdevSimDev`/`BpfNetdevSim`, helpers for listing/pinning programs/maps, extack/verifier-log checks, and the long main flow that tests TC offload, XDP offload, multi-attach, device-bound program reuse, namespace visibility, map operations, and teardown/orphan semantics. Dependencies are broad: root, bpftool, netdevsim, debugfs, tc/ip JSON output, compiled sample BPF objects, and modern kernel offload features. Risks/study notes: this is effectively a full-feature regression harness; many checks are timing-sensitive and rely on driver-specific debugfs controls and exact extack strings.
