# Research: sources/bpf-next/drivers/fpga/altera-fpga2sdram.c

Source group: `group-001301-c6092ad3f847`
Grouped report: `Docs/researches/groups/group-001301-c6092ad3f847_research.md`

## `sources/bpf-next/drivers/fpga/altera-fpga2sdram.c`
- Purpose: bridge driver controlling Altera SoCFPGA FPGA-to-SDRAM connectivity by toggling configured SDRAM ports.
- Important symbols: `struct alt_fpga2sdram_data` stores SDR controller regmap and handoff-derived mask; bridge ops are simple `enable_show`/`enable_set`.
- Dependencies/config: reads handoff mask from system manager register `SYSMGR_ISWGRP_HANDOFF3`; uses syscon regmaps for `"altr,sdr-ctl"` and `"altr,sys-mgr"`; optional DT property `bridge-enable` sets initial state.
- Integration role: registers a single `fpga_bridge` named `fpga2sdram` for use by the FPGA region/reconfiguration flow.
- Risks/study notes: this driver only enables/disables previously configured ports and explicitly does not support live port reconfiguration; correctness depends on bootloader-populated handoff state.
