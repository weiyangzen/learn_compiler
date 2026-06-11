# Research: sources/bpf-next/drivers/media/usb/dvb-usb-v2/mxl111sf-tuner.h

Source group: `group-002248-060a57e63bdd`
Grouped report: `Docs/researches/groups/group-002248-060a57e63bdd_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/mxl111sf-tuner.h`
- Purpose: public attach/config header for the MxL111SF tuner module.
- Important symbols: `enum mxl_if_freq`, `struct mxl111sf_tuner_config`, `mxl111sf_tuner_attach()`.
- Integration role: lets the USB bridge pass IF frequency policy, inversion, and low-level access callbacks into the tuner module.
- Study notes: the enum values are register encodings, not Hz; actual Hz mapping is implemented in `mxl111sf-tuner.c`.
