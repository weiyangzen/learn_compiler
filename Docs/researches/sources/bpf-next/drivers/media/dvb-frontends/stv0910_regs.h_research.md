# Research: sources/bpf-next/drivers/media/dvb-frontends/stv0910_regs.h

Source group: `group-002126-42088bdf88bc`
Grouped report: `Docs/researches/groups/group-002126-42088bdf88bc_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/stv0910_regs.h`
- Generated-style register/field definition header for the STV0910, covering global registers plus duplicated P1/P2 demod register spaces.
- Important pattern: `RSTV0910_*` macros are raw 16-bit register addresses; `FSTV0910_*` encodes register address, bit offset, and mask into one constant consumed by `write_field` in `stv0910.c`.
- Integration role: this file is the ABI between driver logic and hardware programming sequences. It defines all offsets used for tuning, TS output, BER counters, DiSEqC, PLL/mclock setup, and multistream filtering.
- Risks: correctness is entirely macro-driven, so any bad field encoding corrupts unrelated bits; there is extensive P1/P2 duplication and many magic values depend on these constants matching the datasheet exactly.
- Study notes: `STV0910_NBREGS` and `STV0910_NBFIELDS` signal that this was likely machine-generated from vendor register metadata.
