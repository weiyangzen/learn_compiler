# Research: sources/bpf-next/drivers/media/radio/radio-cadet.c

Source group: `group-002227-230147aa7b5c`
Grouped report: `Docs/researches/groups/group-002227-230147aa7b5c_research.md`

## `sources/bpf-next/drivers/media/radio/radio-cadet.c`
- Purpose: standalone ISA V4L2 driver for ADS Cadet AM/FM/RDS hardware, not using the `radio-isa` helper because it implements richer behavior such as AM/FM bands and RDS reads.
- Important symbols/deps: `struct cadet`, dual-band `bands[]`, tuner shift-register read/write helpers (`cadet_gettune`, `cadet_settune`), RDS FIFO/timer machinery, custom file ops with `.read`/`.poll`, optional PnP probing plus manual unsafe probing fallback.
- Integration/risk/study notes: broader feature set than the generic ISA framework, including `V4L2_CAP_RDS_CAPTURE`; tuning picks AM/FM band from requested frequency. Risks are timer-driven FIFO polling, single global device instance, and nontrivial low-level bit-banging with magic register values.
