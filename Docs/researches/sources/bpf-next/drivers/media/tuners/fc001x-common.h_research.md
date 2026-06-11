# Research: sources/bpf-next/drivers/media/tuners/fc001x-common.h

Source group: `group-002238-efd4c5540893`
Grouped report: `Docs/researches/groups/group-002238-efd4c5540893_research.md`

## `sources/bpf-next/drivers/media/tuners/fc001x-common.h`
- Purpose: shared enums for FC0012/FC0013.
- Important symbols: `enum fc001x_xtal_freq` and callback command `FC_FE_CALLBACK_VHF_ENABLE`.
- Dependencies: none.
- Integration role: common ABI between tuner drivers and their demod/frontend host.
- Risks: only one callback command is defined, so any broader frontend coordination must live elsewhere.
- Study notes: small but central for understanding crystal-rate branches in both FC0012 and FC0013.
