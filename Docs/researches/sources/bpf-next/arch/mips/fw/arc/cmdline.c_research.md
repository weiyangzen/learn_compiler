# Research: sources/bpf-next/arch/mips/fw/arc/cmdline.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/fw/arc/cmdline.c`
Purpose: constructs `arcs_cmdline` from ARC argv while filtering and remapping firmware variables. Key symbols: `ignored[]`, `used_arc[][2]`, `move_firmware_args()`, `prom_init_cmdline()`. Dependencies/integration: consumes ARC argv pointers from firmware and moves variables like `OSLoadPartition=` to Linux-style `root=` first so later args can override them. Risks/study: copies into `arcs_cmdline` with `strcat()/memcpy()` and no explicit size cap; filtering assumes known firmware variable naming.
