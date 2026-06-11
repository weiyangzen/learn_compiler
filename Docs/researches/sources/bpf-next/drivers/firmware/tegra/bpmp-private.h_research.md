# Research: sources/bpf-next/drivers/firmware/tegra/bpmp-private.h

Source group: `group-001299-53f6e41f693c`
Grouped report: `Docs/researches/groups/group-001299-53f6e41f693c_research.md`

## `sources/bpf-next/drivers/firmware/tegra/bpmp-private.h`
- Purpose: private backend interface between the generic BPMP core and SoC-specific transport implementations.
- Important symbols: `struct tegra_bpmp_ops` defines lifecycle hooks plus request/response readiness checks, ack/post operations, doorbell signaling, and optional resume reinitialization; exported backend tables are `tegra186_bpmp_ops` and `tegra210_bpmp_ops`.
- Dependencies/integration: included by `bpmp.c`, `bpmp-tegra186.c`, and `bpmp-tegra210.c`; the core dispatches all low-level IPC behavior through this vtable.
- Risks/study notes: this header is the contract boundary; differences in handshake semantics, interrupting, and reset recovery are isolated behind these hooks.
