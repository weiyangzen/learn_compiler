## `sources/bpf-next/drivers/media/dvb-frontends/stv090x.c`
- Main Linux DVB frontend driver for STV0900/STV0903 satellite demodulators. It implements probe/attach, hardware setup, tuning/search, lock acquisition, signal metrics, DiSEqC control, TS output setup, and power management.
- Important symbols:
  `struct stv090x_dev` and `stv090x_first_dev` manage a per-chip shared object list keyed by I2C adapter/address.
  `stv0900_initval` / `stv0903_initval` and `*_cut20_val` are hard-coded register initialization tables.
  `stv090x_s1cn_tab`, `stv090x_s2cn_tab`, `stv090x_rf_tab` convert raw hardware readings to C/N and RF estimates.
  `stv090x_algo()` is the top-level search state machine.
  `stv090x_delivery_search()`, `stv090x_start_search()`, `stv090x_blind_search()`, `stv090x_get_coldlock()`, `stv090x_sw_algo()`, and `stv090x_optimize_track()` form the tuning/lock pipeline.
- Dependencies:
  Linux I2C, mutex, module, and DVB frontend APIs.
  `stv090x.h` supplies board-facing configuration and callbacks.
  `stv090x_priv.h` supplies runtime state, enums, and register helper macros.
  `stv090x_reg.h` supplies the register/bitfield map.
  Tuner integration is callback-driven via `stv090x_config` (`tuner_set_frequency`, `tuner_set_bandwidth`, `tuner_get_status`, `tuner_init`, `tuner_sleep`, optional I2C lock callback).
- Integration role:
  The file bridges generic DVB frontend ops to this demodulator’s register interface. It supports both direct `stv090x_attach()` use and I2C-driver probe via platform data. Dual-demod STV0900 instances share `stv090x_internal` so clocks, version, and shared locks are coordinated.
- Search/lock behavior:
  The driver distinguishes blind, cold, and warm search.
  It configures delivery mode (DVB-S1/DSS/DVB-S2/auto), programs search windows for carrier and symbol rate, polls demod/FEC/TS lock bits, and re-optimizes carrier loop / Viterbi / TS settings after lock.
  DVB-S2 multistream support is surfaced when `dev_ver >= 0x30`, and PLS/MIS are programmed through `stv090x_set_pls()` / `stv090x_set_mis()`.
- Risks:
  Much of the behavior depends on opaque magic constants and chip-cut conditionals (`dev_ver <= 0x20`, `>= 0x30`), so regressions are likely if a new silicon revision behaves differently.
  Most error paths collapse to `-1`, which loses errno detail.
  `stv090x_setup()` has an unreachable `else if (state->internal->dev_ver > 0x30)` after `if (>= 0x20)`, so the “incomplete support” notice never executes.
  `stv090x_read_per()` is wired into `.read_ber`, which is semantically confusing even if intentional.
  Shared-device lifetime relies on manual reference counting in `num_used`; mistakes here would affect dual-demod setups.
- Study notes:
  Read this file around `stv090x_algo()` first, then trace downward into `delivery_search`, `start_search`, and `optimize_track`.
  Keep the `STV090x_READ_DEMOD` / `STV090x_WRITE_DEMOD` macros in mind, because nearly every operation is per-path register indirection.

## `sources/bpf-next/drivers/media/dvb-frontends/stv090x.h`
- Public board-integration header for the STV090x demodulator driver.
- Important symbols:
  Enums define demod instance, chip type, LDPC mode, TS output mode, clock source, I2C repeater level, and ADC range.
  `struct stv090x_config` is the main integration contract. It carries chip identity, crystal/address, TS mode/clock settings, repeater level, tuner analog parameters, DiSEqC mode, and a large tuner callback table.
  `stv090x_attach()` is the exported attach entry point when the driver is reachable.
- Dependencies:
  `media/dvb_frontend.h` and tuner-related kernel types.
  The callback surface assumes an external tuner driver implements frequency, bandwidth, gain, refclk, power-state, and status operations.
- Integration role:
  This header is what board code fills in before attaching the frontend or passing platform data to the I2C driver. The driver also writes back helper callbacks through `set_gpio` and `get_dvb_frontend`.
- Risks:
  Several configuration fields are raw integers (`u8`, `u32`) with comments describing defaults, but the header itself does not enforce valid ranges or combinations.
  Optional tuner callbacks are widely used conditionally in the `.c` file, so missing callbacks alter feature behavior rather than causing compile-time failures.
- Study notes:
  Treat `stv090x_config` as the driver ABI. To understand a board integration, map each populated callback here to the call sites in `stv090x.c`.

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
