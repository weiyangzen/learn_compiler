# Research: sources/bpf-next/drivers/ras/Makefile

Source group: `group-003119-eb81e2af99aa`
Grouped report: `Docs/researches/groups/group-003119-eb81e2af99aa_research.md`

## `sources/bpf-next/drivers/ras/Makefile`
- Purpose: build manifest for the RAS subtree.
- Important symbols/configuration: `ras.o`, optional `debugfs.o`, `cec.o`, `amd/fmpm.o`, and unconditional descent into `amd/atl/`.
- Dependencies: driven by `CONFIG_RAS`, `CONFIG_DEBUG_FS`, `CONFIG_RAS_CEC`, and `CONFIG_RAS_FMPM`.
- Integration role: ensures ATL sources are built as part of the AMD RAS subtree when selected.
- Risks: none visible.
- Study notes: `obj-y += amd/atl/` means the ATL subdir is always traversed, but actual library linkage still depends on its own config.
