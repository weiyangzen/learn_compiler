# Research: sources/bpf-next/drivers/media/i2c/ths8200_regs.h

Source group: `group-002152-9eff54f081c2`
Grouped report: `Docs/researches/groups/group-002152-9eff54f081c2_research.md`

## `sources/bpf-next/drivers/media/i2c/ths8200_regs.h`
- Purpose: register-offset header for `ths8200.c`; it is the hardware map that makes the encoder programming readable.
- Important symbols/config: defines all `THS8200_*` register addresses used by probe, status logging, core init, and timing-generator setup.
- Study notes/risks: this header is mostly offsets, not bitfield documentation, so the C file still carries many magic masks; `THS8200_CSM_MULT_RCR_LSB` is defined twice with the same value (`0x4e`), which is harmless to the compiler but signals maintenance drift.
