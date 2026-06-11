# Research: sources/bpf-next/net/xdp/Makefile

Source group: `group-004158-dbcbe5b0c60f`
Grouped report: `Docs/researches/groups/group-004158-dbcbe5b0c60f_research.md`

## `sources/bpf-next/net/xdp/Makefile`
- Purpose: build composition for AF_XDP and XDP UMEM support.
- Important symbols/config: `CONFIG_XDP_SOCKETS` builds `xsk.o`, `xdp_umem.o`, queue/map/pool code; `CONFIG_XDP_SOCKETS_DIAG` adds `xsk_diag.o`.
- Dependencies/integration: clarifies the AF_XDP split between socket core, queue ABI, UMEM, and BPF map support.
- Risks/study notes: `xskmap.o` is part of the core XDP sockets feature, not the optional diag layer.
