# Research: sources/bpf-next/drivers/media/usb/dvb-usb-v2/mxl111sf-tuner.c

Source group: `group-002248-060a57e63bdd`
Grouped report: `Docs/researches/groups/group-002248-060a57e63bdd_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/mxl111sf-tuner.c`
- Purpose: standalone CMOS tuner module for the MxL111SF analog/RF front-end.
- Important symbols: `struct mxl111sf_tuner_state`; callback indirection via `mxl111sf_tuner_config`; `mxl111sf_calc_phy_tune_regs()`; `mxl1x1sf_tune_rf()`; `mxl111sf_tuner_set_params()`; status/RF-strength getters.
- Dependencies: parent supplies register access/programming and `top_master_ctrl`; uses constants from `mxl111sf-reg.h` and frontend properties from DVB core.
- Integration role: attached by `mxl111sf.c` after one or more frontends are present; also replaces frontend signal-strength reads with tuner RF-power reads.
- Risks: `mxl_phy_tune_rf[]` is a mutable static register script shared across devices; frequency computation truncates to integer MHz*64; unsupported delivery systems or missing bandwidth cause hard failure.
- Study notes: bandwidth code `0/1/6/7/8` is driver-internal and maps ATSC/QAM/DVB-T widths into a single RF-programming path.
