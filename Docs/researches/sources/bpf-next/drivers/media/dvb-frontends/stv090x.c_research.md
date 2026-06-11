# Research: sources/bpf-next/drivers/media/dvb-frontends/stv090x.c

Source group: `group-002125-6aa9e807e71a`
Grouped report: `Docs/researches/groups/group-002125-6aa9e807e71a_research.md`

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
