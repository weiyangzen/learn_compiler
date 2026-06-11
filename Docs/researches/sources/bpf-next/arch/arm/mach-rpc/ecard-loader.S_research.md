# Research: sources/bpf-next/arch/arm/mach-rpc/ecard-loader.S

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-rpc/ecard-loader.S`
Assembly shims that call expansion-card ROM loader entrypoints in a RISC OS-like register/SPSR setup for byte reads and reset. It exists because card loaders are foreign code blobs; study notes: register conventions here are part of the expansion-card ABI.
