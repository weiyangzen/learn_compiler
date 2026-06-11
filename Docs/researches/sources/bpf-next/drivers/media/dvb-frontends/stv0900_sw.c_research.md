# Research: sources/bpf-next/drivers/media/dvb-frontends/stv0900_sw.c

Source group: `group-002124-080b366061bc`
Grouped report: `Docs/researches/groups/group-002124-080b366061bc_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/stv0900_sw.c`
Purpose: software-side acquisition, fallback search, blind-search, lock verification, and post-lock optimization for the STV0900 demodulator. This is the main search policy layer sitting above raw register I/O.

- `shiftx()` is the small but central bank-selection primitive backing the macros in `stv0900_reg.h`; for `demod == 1` it subtracts the caller-provided offset to retarget P1 aliases.
- Top-level flow is `stv0900_algo()`:
  - reset/init hardware state,
  - program search bandwidth and symbol-rate limits,
  - configure tuner and search standard,
  - run one of three algorithms: `STV0900_BLIND_SEARCH`, `STV0900_COLD_START`, or `STV0900_WARM_START`,
  - derive signal parameters,
  - apply tracking/post-lock optimization,
  - verify demod/FEC/TS lock.
- Search helpers:
  - `stv0900_get_lock_timeout()` picks demod/FEC timeouts from symbol rate and algorithm.
  - `stv0900_get_demod_cold_lock()` handles normal cold-start acquisition, with extra low-symbol-rate stepping and tuner retunes when needed.
  - `stv0900_sw_algo()` and `stv0900_search_carr_sw_loop()` are fallback carrier search loops that rewrite `CFRINIT*` and restart the demod in steps/zigzag.
  - `stv0900_check_signal_presence()` gates out false acquisition attempts using carrier offset and AGC2 integrator thresholds.
- Blind-search path is more elaborate:
  - `stv0900_blind_check_agc2_min_level()` first checks whether AGC2 ever reaches a low-enough level across frequency steps.
  - `stv0900_search_srate_coarse()` scans for timing lock and a coarse symbol rate.
  - `stv0900_search_srate_fine()` narrows the symbol-rate window and restarts acquisition around the coarse estimate.
  - `stv0900_blind_search_algo()` iterates `KREFTMG` heuristics until demod lock or a coarse-failure condition.
- Post-lock/measurement helpers:
  - `stv0900_get_symbol_rate()`, `stv0900_get_timing_offst()`, and `stv0900_get_carr_freq()` reconstruct physical values from fixed-point register state.
  - `stv0900_get_signal_params()` fills `intp->result[demod]` with standard, frequency, symbol rate, FEC, modcod, pilots, frame length, rolloff, modulation, and spectrum.
  - `stv0900_track_optimization()` reprograms loops and thresholds based on the detected standard/modulation/frame type and may retune bandwidth after blind search.
- Standard-specific behavior is explicit:
  - DVB-S/DSS use Viterbi setup via `stv0900_set_viterbi_standard()`, `stv0900_set_viterbi_acq()`, `stv0900_set_viterbi_tracq()`, and `stv0900_get_vit_fec()`.
  - DVB-S2 uses modcod/pilot/frame-aware carrier-loop tuning and optional rolloff auto/manual handling in `stv0900_set_dvbs2_rolloff()`.
  - `stv0900_get_standard()` interprets `HEADER_MODE` plus `DSS_DVB` to distinguish DVB-S2, DVB-S1, and DSS.
- Dependencies visible here:
  - Internal state and enums from `stv0900.h`/`stv0900_priv.h`.
  - Register aliases from `stv0900_reg.h`.
  - External helpers not defined here: `stv0900_read_reg`, `stv0900_write_reg`, `stv0900_write_bits`, `stv0900_get_bits`, `stv0900_get_demod_lock`, `stv0900_start_search`, tuner control helpers, `stv0900_get_optim_*`, `stv0900_activate_s2_modcod*`, `stv0900_stop_all_s2_modcod`, `ge2comp`, `MAKEWORD`, `MSB`, `LSB`, `msleep`.
- Integration role: this is the driver’s acquisition engine for `dvb_frontend` operations. It translates high-level tuning intent in `stv0900_internal` into concrete register sequences and returns signal classification/lock status back to the frontend stack.
- Risks:
  - Heavy use of chip-cut conditionals (`chip_id == 0x10`, `<= 0x20`, `>= 0x30`) with hard-coded register literals makes behavior highly revision-specific and hard to refactor safely.
  - Arithmetic is fixed-point and shift/divide based; truncation and overflow sensitivity are real, especially in symbol-rate and carrier computations.
  - Blocking `msleep()` loops make the algorithm latency-sensitive and potentially slow under marginal-signal conditions.
  - Register macros rely on a local `demod` variable name; accidental scope/name changes would silently retarget accesses.
  - Many thresholds are heuristic (`AGC2`, timing counts, power thresholds, retry counts), so regressions are easy if companion helpers or tuner behavior change.
- Study notes: read this file as a state machine with three phases: pre-search programming, acquisition variant, post-lock refinement. The most important control points are `DMDCFGMD`, `DMDISTATE`, `CFRINIT*`, `SFR*`, `HEADER_MODE`, `PKTDELIN_LOCK`, and `TSFIFO_LINEOK`.
