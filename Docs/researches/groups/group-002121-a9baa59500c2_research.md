## `sources/bpf-next/drivers/media/dvb-frontends/si21xx.c`
- Purpose: DVB-S demodulator driver for Silicon Labs SI2109/SI2110, exposing a `dvb_frontend` with init, tune, status, DiSEqC, LNB voltage/tone, and sleep operations.
- Important symbols/config: large register map macros; `struct si21xx_state` caches `i2c`, config, frontend, `errmode`, and ADC sample rate `fs`; `serit_sp1511lhb_inittab[]` is the hard-coded bring-up script; `si21xx_ops` binds Linux DVB callbacks.
- Dependencies/integration: talks over raw I2C via `i2c_transfer`; consumes `struct si21xx_config` from `si21xx.h`; integrates with DVB core through `dvb_frontend_ops`, tuner properties in `dtv_property_cache`, and SEC/DiSEqC APIs.
- Risks: many write/read call sites ignore return values (`si21xx_init`, `si21xx_set_symbolrate`, status readers); `si21_readreg()` returns data even on transfer failure, so callers cannot distinguish stale/invalid reads; tuning math is heavily magic-number based and unit conversions are non-obvious (`frequency` scaled by 10, `symbol_rate / 100`), making regression risk high.
- Study notes: tuning flow is `set_frontend` -> sample-rate/interference heuristic -> PLL/coarse/fine tune registers -> `si21xx_setacquire`; lock decoding in `si21_read_status()` bit-reorders `LOCK_STATUS_REG_1`; attach accepts only chip IDs `0x04` and `0x14`.

## `sources/bpf-next/drivers/media/dvb-frontends/si21xx.h`
- Purpose: public attach/config header for the SI21xx demod driver.
- Important symbols/config: `struct si21xx_config` only carries demod I2C address and `min_delay_ms`; `si21xx_attach()` is Kconfig-gated; `si21xx_writeregister()` is a thin helper that dispatches through `fe->ops.write`.
- Dependencies/integration: includes both legacy `<linux/dvb/frontend.h>` and media frontend API; callers must provide a ready `i2c_adapter`.
- Risks: `min_delay_ms` is defined but not used in visible implementation; helper depends on `fe->ops.write` semantics being exactly 2-byte register writes.

## `sources/bpf-next/drivers/media/dvb-frontends/sp2.c`
- Purpose: I2C driver for CIMaX SP2/SP2HF Common Interface hardware, wrapping CI CAM access behind `dvb_ca_en50221`.
- Important symbols/config: `sp2_read_i2c()`/`sp2_write_i2c()` handle register I/O; `sp2_ci_op_cam()` switches between attribute and I/O access modes and delegates actual CAM transactions through `s->ci_control`; `sp2_init()` seeds device registers from `cimax_init[34]` and registers CA callbacks.
- Dependencies/integration: Linux I2C client driver (`module_i2c_driver`), `dvb_ca_en50221_init/release`, platform data via `struct sp2_config`, and device-specific callback `ci_control`.
- Risks: only slot 0 is supported everywhere; `sp2_ci_slot_ts_enable()` ignores the return value of `sp2_read_i2c()` before modifying `buf`; `ci_control` is stored as `void *` then cast to a function pointer, which is type-unsafe in C and easy to misuse.
- Study notes: register `0x00` is central for reset, detection, access-mode bits, and TS enable; status polling is intentionally throttled to once per second with `next_status_checked_time`.

## `sources/bpf-next/drivers/media/dvb-frontends/sp2.h`
- Purpose: public interface for SP2 CI support.
- Important symbols/config: `struct sp2_config` supplies owning `dvb_adapter`, opaque `priv`, and device-specific `ci_control`; exports the CA callback entry points.
- Dependencies/integration: consumers instantiate this via platform data on an I2C device and rely on `sp2.c` to register with DVB CA core.
- Risks: header documents `ci_control` only as `void *`, so the real required callback signature is implicit and easy to get wrong.

## `sources/bpf-next/drivers/media/dvb-frontends/sp2_priv.h`
- Purpose: private state and bit definitions shared by SP2 implementation.
- Important symbols/config: `struct sp2` stores client, adapter, CA object, cached module access type, throttled status timestamp, and callback context; macros define access types and module control register bits like `SP2_MOD_CTL_DET`, `TSIEN`, `TSOEN`, `RST`.
- Dependencies/integration: pulls in public `sp2.h` plus `dvb_frontend.h`; used only by the driver internals.
- Risks: `ci_control` remains untyped here too; there is no locking around mutable fields like `module_access_type` or `status`.

## `sources/bpf-next/drivers/media/dvb-frontends/sp887x.c`
- Purpose: DVB-T demodulator driver for the Spase SP887x, including firmware upload, frontend parameter programming, and status/statistics reporting.
- Important symbols/config: `SP887X_DEFAULT_FIRMWARE`; `struct sp887x_state`; register helpers for 12-bit register space; `sp887x_initial_setup()` uploads exactly `0x4000` firmware bytes after skipping a 10-byte header; `configure_reg0xc05()` encodes modulation/hierarchy/FEC into one control register.
- Dependencies/integration: DVB frontend core, I2C transport, external firmware via `config->request_firmware`, and tuner callbacks through `fe->ops.tuner_ops`.
- Risks: firmware ABI is rigid and barely validated beyond minimum size; several code paths use magic register values without symbolic names; tuner adjustment requests detected in `sp887x_read_status()` are only logged, not acted on.
- Study notes: init is lazy on first `.init`; `set_frontend` stops the internal microcontroller, programs tuner/offset/bandwidth settings, then restarts it; `i2c_gate_ctrl` is provided because downstream tuners sit behind the demod.

## `sources/bpf-next/drivers/media/dvb-frontends/sp887x.h`
- Purpose: attach/config header for SP887x.
- Important symbols/config: `struct sp887x_config` contains demod I2C address and a firmware request callback; `sp887x_attach()` is Kconfig-gated.
- Dependencies/integration: depends on firmware API and DVB frontend API; attach caller owns the firmware-loading policy.
- Risks: callback takes `char *name` rather than `const char *`, reflecting older API style; no helper wrappers or compile-time validation for callback presence.

## `sources/bpf-next/drivers/media/dvb-frontends/stb0899_algo.c`
- Purpose: core acquisition/search algorithms for STB0899 across DVB-S and DVB-S2, including symbol-rate programming, subrange scanning, derotator control, timing/carrier/data lock, and DVB-S2 UWP/CSM/BTR/CRL setup.
- Important symbols/config: `stb0899_set_srate()`, `stb0899_dvbs_algo()`, `stb0899_dvbs2_algo()` are the main entry points; many helpers manipulate `state->internal` fields such as `derot_freq`, `sub_range`, `inversion`, `modcod`, and `master_clk`.
- Dependencies/integration: relies on low-level register access/macros from `stb0899_drv.c`, `stb0899_priv.h`, and `stb0899_reg.h`; uses tuner callbacks indirectly through gate control and config hooks.
- Risks: algorithm code is timing-sensitive and full of empirically tuned constants; loops often depend on polling plus sleeps with limited error reporting; integer math and sign handling are dense, so unit mistakes or overflow bugs would be hard to spot.
- Study notes: DVB-S path is a staged search (`timing -> carrier -> data -> range`); DVB-S2 path is more state-machine oriented, with recalculated decimation/loop gains and fallback to IQ inversion toggle on failed FEC lock.

## `sources/bpf-next/drivers/media/dvb-frontends/stb0899_cfg.h`
- Purpose: static initialization tables and default DVB-S2 tuning constants for STB0899.
- Important symbols/config: `stb0899_s2_init_2[]`, `stb0899_s2_init_4[]`, `stb0899_s1_init_5[]` are sentinel-terminated register/value arrays; trailing macros define defaults for ES/N0 averaging, UWP thresholds, BTR/CRL bit widths, and LDPC iteration limits.
- Dependencies/integration: meant to populate `struct stb0899_config` fields consumed by `stb0899_init()`.
- Risks: almost entirely magic values; correctness depends on matching chip revision/board design; no metadata ties a table to a specific hardware variant in this file itself.
- Study notes: this header is effectively part of the hardware ABI; the driver assumes these arrays are walked until `0xffff`/`0xffffffff` sentinels.

## `sources/bpf-next/drivers/media/dvb-frontends/stb0899_drv.c`
- Purpose: main STB0899 frontend driver implementation, covering register I/O, initialization, delivery-system switching, DiSEqC, signal metrics, attach, and the custom search hook that dispatches into `stb0899_algo.c`.
- Important symbols/config: low-level accessors (`stb0899_read_reg`, `stb0899_write_regs`, `_stb0899_read_s2reg`, `stb0899_write_s2reg`) implement the device’s split S1/S2 address model and the documented `0xf2xx/0xf6xx` read-after-access workaround; `stb0899_search()` is the DVB core-facing tune routine.
- Dependencies/integration: heavy dependence on `stb0899_config` callbacks for tuner frequency/bandwidth/gain; integrates with DVB via custom search API (`DVBFE_ALGO_CUSTOM`), SEC controls, and frontend status/stat reporting.
- Risks: `search_lock` exists in state but is unused in visible code; verbose debug macro logic is nonstandard and easy to misread; delivery-specific status/BER/SNR handling depends on cached `internal.lock` and previously read control registers, so stale state can affect reporting.
- Study notes: attach wakes the chip, validates S2 demod/FEC IDs, and seeds frontend ops; `stb0899_set_delivery()` flips multiple transport/FEC/clock registers between DVB-S, DVB-S2, and DSS modes before search starts.

## `sources/bpf-next/drivers/media/dvb-frontends/stb0899_drv.h`
- Purpose: public configuration and attach header for STB0899.
- Important symbols/config: register-table structs `stb0899_s1_reg`/`stb0899_s2_reg`; `enum stb0899_inversion`; `struct stb0899_postproc` for GPIO-driven side effects; large `struct stb0899_config` bundling init tables, clock values, DVB-S2 algorithm constants, TS formatting, and tuner callback hooks.
- Dependencies/integration: board drivers must fully populate this config; `stb0899_attach()` is Kconfig-gated.
- Risks: config is broad and low-level, so callers can misconfigure both hardware init and runtime algorithm constants; several fields are opaque without matching datasheet knowledge.

## `sources/bpf-next/drivers/media/dvb-frontends/stb0899_priv.h`
- Purpose: private shared definitions for STB0899 implementation and algorithms.
- Important symbols/config: `dprintk` verbosity macro; field helpers like `MAKEWORD32`, `STB0899_GETFIELD`, `STB0899_SETFIELD_VAL`; enums for lock/search states, modcods, frames, FECs; `struct stb0899_internal` and `struct stb0899_state` hold algorithm working state and cached frontend parameters.
- Dependencies/integration: consumed by both `stb0899_drv.c` and `stb0899_algo.c`; assumes bitfield offsets/widths from `stb0899_reg.h`.
- Risks: macros do not protect against side effects and assume bit widths fit `1 << width`; `search_lock` is declared in state but no visible initialization/use exists in this subset.
- Study notes: `internal` is the real algorithm state machine; many reported metrics and subsequent tune defaults come from values stored here after successful acquisition.

## `sources/bpf-next/drivers/media/dvb-frontends/stb0899_reg.h`
- Purpose: exhaustive register/bitfield map for STB0899 S1 demod, S2 demod, S2 FEC, GPIO, I2C repeater, and DiSEqC blocks.
- Important symbols/config: address constants for every register domain plus `OFFST_`/`WIDTH_` metadata used by field extraction macros; also defines special device selectors `STB0899_S2DEMOD` and `STB0899_S2FEC`.
- Dependencies/integration: foundational header for all STB0899 code; field macros in `stb0899_priv.h` depend on these names matching exactly.
- Risks: this is ABI-critical boilerplate; typos in offsets/widths would silently corrupt bitfield programming. One visible oddity is duplicate/overlapping naming patterns and a few suspicious offset labels, which merit cross-checking against datasheet before modification.
- Study notes: understanding driver behavior usually starts here, because most algorithm code writes raw values through these symbolic fields rather than higher-level abstractions.

## `sources/bpf-next/drivers/media/dvb-frontends/stb6000.c`
- Purpose: DVB-S silicon tuner driver for STB6000, attached onto an existing frontend’s `tuner_ops`.
- Important symbols/config: `struct stb6000_priv` caches I2C address, adapter, and last frequency; `stb6000_set_params()` computes PLL divisors and bandwidth from frontend properties and emits two I2C programming sequences; `stb6000_tuner_ops` exports sleep/set/get frequency.
- Dependencies/integration: depends on an upstream demod’s `i2c_gate_ctrl`; consumes `dtv_property_cache.frequency` and `symbol_rate`; attaches by copying tuner ops into an existing `dvb_frontend`.
- Risks: register programming is almost entirely magic constants and threshold ladders; frequency validity check is hard-coded to 950–2150 MHz and returns plain `-1` on failure; no lock/readback verification after programming.
- Study notes: tuning uses different VCO division paths below/above 1075 MHz; `get_frequency()` reports cached programmed frequency, not hardware-readback.

## `sources/bpf-next/drivers/media/dvb-frontends/stb6000.h`
- Purpose: public attach header for the STB6000 tuner.
- Important symbols/config: single exported `stb6000_attach()` with Kconfig-gated stub; attach takes an existing frontend, tuner address, and I2C adapter.
- Dependencies/integration: intended for board or demod drivers to stack this tuner underneath a frontend.
- Risks: API is minimal and assumes the caller provides a frontend whose demod exposes any needed I2C gate control.
