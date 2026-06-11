# Research: sources/bpf-next/drivers/media/usb/dvb-usb-v2/mxl111sf-demod.c

Source group: `group-002248-060a57e63bdd`
Grouped report: `Docs/researches/groups/group-002248-060a57e63bdd_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/mxl111sf-demod.c`
- Purpose: standalone DVB-T demodulator module for MaxLinear MxL111SF, exposing a `dvb_frontend`.
- Important symbols: `struct mxl111sf_demod_state`; callback indirection via `mxl111sf_demod_config`; TPS readers (`mxl1x1sf_demod_get_tps_*`); lock readers; `mxl111sf_demod_set_frontend()` which calls the tuner, applies a PHY PLL patch, then resets IRQ status.
- Dependencies: register definitions from `mxl111sf-reg.h`; transport callbacks are provided by the parent USB driver through `read_reg`, `write_reg`, and `program_regs`.
- Integration role: used by `mxl111sf.c` when the device is run in SoC/DVB-T mode; reports frontend caps and feeds DVB core status/SNR/BER/UCBLOCKS.
- Risks: BER/SNR math is effectively disabled unless `MXL111SF_DEMOD_ENABLE_CALCULATIONS` is defined, so BER/SNR can legitimately read as zero; unexpected register values fall through without initializing output enums; `get_frontend()` ignores helper return codes.
- Study notes: lock status is composed from several separate demod bits, not a single hardware “locked” flag.
