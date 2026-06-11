# Research: sources/bpf-next/arch/microblaze/kernel/cpu/cpuinfo.c

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/cpu/cpuinfo.c`
Holds the authoritative CPU-version and FPGA-family lookup tables, global `cpuinfo`, and setup functions for CPU features and clock rate. `setup_cpuinfo()` chooses static vs PVR-backed population, while `setup_cpuinfo_clk()` pulls clock from CCF or DTS; notable study risk: comments in `cpu_has_pvr()`/switch handling disagree on “simple/full” return meanings, and the saved `cpu` node is `of_node_put()`’d before later clock use, which is a lifetime smell.
