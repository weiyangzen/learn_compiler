# Research: sources/bpf-next/arch/powerpc/include/asm/systemcfg.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/systemcfg.h`
Purpose: defines the PPC64 `struct systemcfg` layout and ABI version markers (`SYSTEMCFG_MAJOR/MINOR`) for boot/runtime-exported machine data such as CPU count, memory size, timebase frequency, and L1 cache sizes. Dependencies/integration: gated by `CONFIG_PPC64`, uses fixed-width Linux types, and exports `extern struct systemcfg *systemcfg`; risk/study note: many fields are marked `(NU)` and comments imply legacy compatibility constraints, so offsets and versioning are more important here than semantics.
