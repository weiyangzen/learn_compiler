# Research: sources/bpf-next/arch/microblaze/kernel/cpu/cpuinfo-static.c

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/cpu/cpuinfo-static.c`
Builds `cpuinfo` from device-tree properties plus `CONFIG_XILINX_MICROBLAZE0_*` constants, then resolves version/family strings through lookup tables. This is the non-PVR or baseline path and depends on a helper like `fcpu()` plus Kconfig-generated strings; risks are DTS/Kconfig mismatches, heuristic cache-line defaults when properties are missing, and legacy special-case fixups such as the mb3/spartan2 multiplier rule.
