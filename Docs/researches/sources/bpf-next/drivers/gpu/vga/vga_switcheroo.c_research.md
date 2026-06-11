# Research: sources/bpf-next/drivers/gpu/vga/vga_switcheroo.c

Source group: `group-001850-3d57c64145e0`
Grouped report: `Docs/researches/groups/group-001850-3d57c64145e0_research.md`

## `sources/bpf-next/drivers/gpu/vga/vga_switcheroo.c`
Core hybrid-GPU switch/power subsystem for muxed and muxless laptops. It manages registered GPU/audio clients and one handler, exposes manual control through debugfs, handles delayed switching and DDC line switching, and augments runtime PM with handler-controlled power switching.

Key symbols are the global `vgasr_priv`, client/handler registration APIs, `vga_switchto_stage1/2`, the debugfs `switch` command parser, DDC lock/unlock helpers, and runtime-PM domain helpers. Risks are high statefulness and callback dependence: a single global instance, multiple locks, string-driven debugfs control, handler/client cooperation requirements, and different semantics for manual power control versus driver runtime PM.
