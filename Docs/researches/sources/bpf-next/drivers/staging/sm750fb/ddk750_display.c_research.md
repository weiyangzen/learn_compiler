# Research: sources/bpf-next/drivers/staging/sm750fb/ddk750_display.c

Source group: `group-003350-9a9c555e0cfb`
Grouped report: `Docs/researches/groups/group-003350-9a9c555e0cfb_research.md`

## `sources/bpf-next/drivers/staging/sm750fb/ddk750_display.c`
- Purpose: display-output control for panel/CRT routing, timing/plane enable, panel power sequence, DAC, and DPMS coordination.
- Important symbols: `set_display_control()`, `primary_wait_vertical_sync()`, `sw_panel_power_sequence()`, `ddk750_set_logical_disp_out()`.
- Dependencies/integration: uses register helpers and output bitfield macros from `ddk750_display.h`; calls `set_DAC()` and `ddk750_set_dpms()` from power code.
- Integration role: runtime display mux/control layer above raw timing programming.
- Risks: repeated read/write loops and vertical-sync polling can hang if hardware state is unexpected. `sw_panel_power_sequence()` only ORs bits on each step in the visible code, so “off” sequencing is not symmetrical here.
- Study notes: the `enum disp_output` bit-packing scheme from the header is the key to reading `ddk750_set_logical_disp_out()`.
