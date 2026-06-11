# Research: sources/bpf-next/drivers/media/dvb-frontends/stv090x_priv.h

Source group: `group-002125-6aa9e807e71a`
Grouped report: `Docs/researches/groups/group-002125-6aa9e807e71a_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/stv090x_priv.h`
- Private driver header defining runtime state, internal enums, debug macros, and register access helpers.
- Important symbols:
  `dprintk` implements verbosity-gated logging on top of the module-global `verbose`.
  `STV090x_READ_DEMOD` / `STV090x_WRITE_DEMOD` route logical register accesses to P1 or P2 based on `state->demod`.
  `STV090x_SETFIELD*` / `GETFIELD*` apply `stv090x_reg.h` bitfield metadata.
  `struct stv090x_internal` holds shared-per-chip state: I2C identity, shared locks, master clock, cut/version, and reference count.
  `struct stv090x_state` holds per-frontend runtime state: config, frontend object, search parameters, detected delivery/modulation/FEC info, frequency/srate, bandwidth, and timeouts.
- Dependencies:
  This header depends on `media/dvb_frontend.h` and on register offset/width definitions from `stv090x_reg.h`.
- Integration role:
  It is the glue between the public config and the implementation. Nearly every function in `stv090x.c` mutates or reads `stv090x_state`, and dual-demod sharing works through `stv090x_internal`.
- Risks:
  The macro-heavy style means wrong arguments or side effects can silently misprogram hardware.
  `STV090x_ADDR_OFFST` appears to invert P1/P2 selection relative to `state->demod`; it is not used in the visible code, but would be risky if used elsewhere.
- Study notes:
  Learn the enum domains here before reading search code. The main implementation communicates state mostly by mutating `struct stv090x_state`, not by rich return values.
