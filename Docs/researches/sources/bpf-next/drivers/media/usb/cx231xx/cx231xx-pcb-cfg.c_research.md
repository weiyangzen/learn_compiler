# Research: sources/bpf-next/drivers/media/usb/cx231xx/cx231xx-pcb-cfg.c

Source group: `group-002245-0c0ce6128144`
Grouped report: `Docs/researches/groups/group-002245-0c0ce6128144_research.md`

## `sources/bpf-next/drivers/media/usb/cx231xx/cx231xx-pcb-cfg.c`
- Purpose: decodes the board configuration register and selects one of several predefined PCB/interface scenarios describing which logical functions exist and which USB interface indices they use at high speed and full speed.
- Important symbols/config: static `cx231xx_Scenario[]` table; `initialize_cx231xx()`; scenario indices such as `INDEX_SELFPOWER_DIGITAL_ONLY`, `INDEX_SELFPOWER_DUAL`, `INDEX_BUSPOWER_ANALOG_ONLY`; per-scenario `hs_config_info` / `fs_config_info`.
- Dependencies: `cx231xx-conf-reg.h` for `BOARD_CFG_STAT`; control-register access through `cx231xx_read_ctrl_reg()`; structure definitions from `cx231xx-pcb-cfg.h`.
- Integration role: this populates `dev->current_pcb_config` and `dev->current_scenario_idx`, which the core later uses to compute interface numbers for `usb_set_interface()` calls in `cx231xx_set_alt_setting()` and `cx231xx_set_video_alternate()`.
- Risks: many fields are placeholders (`0`, `NOT_SUPPORTED`, comments like “need update”); `analog_source` is left as `0` in the visible code path despite comments implying later refinement; error codes are inconsistent (`1` vs `-ENODEV`); only a subset of enum-declared scenarios is actually instantiated in the table.
- Study notes: HS and FS interface numbering differ, especially for VANC/HANC; compressor mode is represented by `TS1VIP_TS2_PORT`; `initialize_cx231xx()` currently hard-codes `ts1_source`/`ts2_source` to `SOURCE_TS_BDA` before scenario selection.
