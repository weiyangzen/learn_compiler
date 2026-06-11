# Research: sources/bpf-next/drivers/mtd/nand/raw/mxc_nand.c

Source group: `group-002340-cb101b02f60e`
Grouped report: `Docs/researches/groups/group-002340-cb101b02f60e_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/mxc_nand.c`
- Purpose: unified Freescale/NXP i.MX NAND driver spanning several controller generations (v1, v2.1, v3.x) with per-generation ops tables and both hardware-ECC and software-ECC support.
- Important symbols/configuration: massive per-version register/macro split (`NFC_V1_V2_*` vs `NFC_V3_*`), `mxc_nand_devtype_data` as the main abstraction layer, per-version preset/send/check helpers, OOB layout implementations (`mxc_v1_ooblayout_ops`, `mxc_v2_ooblayout_ops`), and SRAM shuffling helpers (`copy_spare()`, `copy_page_to_sram()`, `copy_page_from_sram()`).
- Dependencies: raw NAND core with `exec_op` parser, platform clocks/IRQs, DT match data for controller version, and optional partition parsing (`cmdlinepart`, `RedBoot`, `ofpart`).
- Integration role: probe selects a devtype table, maps the right register windows, presets the controller, and uses `nand_op_parser_exec_op()` to translate core operations into version-specific low-level primitives. Attach time chooses ECC mode, OOB layout, and read/write hooks based on controller generation and selected ECC engine.
- Risks: behavior differs substantially by IP revision. The driver contains several compatibility quirks: i.MX21 interrupt-status handling, v1/v2 spare-area interleaving, v2/v3 dynamic 4-bit vs 8-bit ECC chosen from OOB availability, and a hard cap of 218 usable OOB bytes to avoid spare-buffer corruption.
- Study notes: start with `mxc_nand_devtype_data` tables, then `preset_v1/v2/v3`, then `mxcnd_do_exec_op()`. The main conceptual hurdle is the SRAM layout: controller reads/writes 512-byte chunks interleaved with partial spare areas, so raw-page order is not the same as the hardware SRAM order.
