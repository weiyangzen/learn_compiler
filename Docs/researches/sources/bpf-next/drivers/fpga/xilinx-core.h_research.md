# Research: sources/bpf-next/drivers/fpga/xilinx-core.h

Source group: `group-001303-67543f173c6a`
Grouped report: `Docs/researches/groups/group-001303-67543f173c6a_research.md`

## `sources/bpf-next/drivers/fpga/xilinx-core.h`
- Purpose: small interface header between transport drivers and the shared Xilinx core logic.
- Important symbols: `struct xilinx_fpga_core` exposes public `dev` and `write()` callback, while shared code fills `prog_b`, `init_b`, `done`; `xilinx_core_probe()` is the single exported entry point.
- Dependencies/integration: transport drivers embed this struct and hand it to `xilinx_core_probe()`.
- Risks: the `write()` callback is the critical contract but minimally documented; transport code must know it may be called both for payload transfer and extra completion padding clocks.
- Study notes: the public/private field split in comments is useful because shared code mutates the GPIO members after probe.
