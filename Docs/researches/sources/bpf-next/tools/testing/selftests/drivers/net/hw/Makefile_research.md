# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/Makefile

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/Makefile`
Hardware-net selftests build manifest. It compile-probes `liburing`/`io_uring_register_ifq` support to conditionally include `iou-zcrx`, lists many Python/shell tests, generates YNL helpers (`ncdevmem`, `toeplitz`), builds BPF objects, and includes both `ynl.mk` and `bpf.mk`; risk note: the feature probe is build-host-dependent and silently excludes tests when dependencies are old.
