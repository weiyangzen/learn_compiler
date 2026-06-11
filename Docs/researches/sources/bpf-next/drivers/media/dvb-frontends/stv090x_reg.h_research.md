# Research: sources/bpf-next/drivers/media/dvb-frontends/stv090x_reg.h

Source group: `group-002125-6aa9e807e71a`
Grouped report: `Docs/researches/groups/group-002125-6aa9e807e71a_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/stv090x_reg.h`
- Hardware register and bitfield definition header for the STV090x family. This is the low-level ABI the driver programs over I2C.
- Important symbols:
  Thousands of `#define`s describe register addresses, address-generating macros for path-specific blocks (`P1`/`P2`), and `OFFST_` / `WIDTH_` metadata for bitfield extraction/insertion.
  Covered blocks include PLL/clocking, I2C repeater, GPIO, DiSEqC TX/RX, AGC, carrier/timing loops, symbol-rate search, DVB-S/S2 demod status, Viterbi/FEC, MIS/PLS, TS output, and error counters.
- Dependencies:
  Consumed by `stv090x_priv.h` helper macros and then by `stv090x.c`.
- Integration role:
  Every hardware action in the driver resolves through this header. It is effectively the chip register spec encoded as C preprocessor macros.
- Risks:
  Any bad address or offset/width macro silently breaks hardware control.
  The file is repetitive and macro-generated in style, so duplicate names, off-by-one address formulas, or stale field layouts are the main maintenance hazards.
- Study notes:
  Use it as a lookup table, not a narrative file. When tracing code, jump directly to the register families it touches: `DMDCFG*`, `CFR*`, `TMG*`, `PDEL*`, `TS*`, `ERR*`, `STOPCLK*`, and `SYNTCTRL`.
