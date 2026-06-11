## `sources/bpf-next/drivers/media/dvb-frontends/cxd2841er.h`
Public attach/config header for the older CXD2841ER-family demodulator. `struct cxd2841er_config` carries the I2C address, crystal selection (`enum cxd2841er_xtal`), and a bitmask of board-policy flags such as gate control, TS serial mode, and “no wait lock”. The two attach entry points split satellite (`cxd2841er_attach_s`) from terrestrial/cable (`cxd2841er_attach_t_c`) and are compiled to warning stubs when `CONFIG_DVB_CXD2841ER` is unreachable. Integration role is pure API surface for board drivers; the main risk is flag misuse because the semantics are packed into raw bits with no type safety or validation here.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2841er_priv.h`
Minimal private header for CXD2841ER-family internals. It defines bus target selectors (`I2C_SLVX`, `I2C_SLVT`), several chip IDs, a DVB-S polling interval constant, a CNR lookup/value pair struct, and a small DVB-T2 profile enum. Dependencies are only implicit consumers in the unseen implementation. Study note: this file is mostly register/protocol metadata, so chip-family branching likely keys off these IDs elsewhere; no behavior is implemented here.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/Kconfig`
Kconfig entry enabling the CXD2880 SPI-based frontend. It exposes `CONFIG_DVB_CXD2880` as a tristate, depends on `DVB_CORE && SPI`, and defaults to module unless media subdrivers are auto-selected. This is the top build-time gate used by the public attach header and Makefile. Risk is low; the main integration point is ensuring SPI is enabled because the driver stack is transport-specific.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/Makefile`
Build manifest for the CXD2880 module. `cxd2880-objs` aggregates the common layer, SPI transport, integration layer, register I/O abstraction, tuner/demod core, DVB-T/T2 mode logic, monitoring code, and a top-level wrapper object (`cxd2880_top.o`, not shown). `obj-$(CONFIG_DVB_CXD2880)` then emits the final `cxd2880.o`. Study note: this file shows the layering clearly: SPI/device I/O -> `tnrdmd` control -> per-standard tuning/monitoring -> top DVB frontend glue.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880.h`
Public attach header for the CXD2880 frontend. `struct cxd2880_config` requires a `spi_device` and an external mutex pointer for serialized SPI access, indicating the core expects the board/top layer to manage bus exclusion. `cxd2880_attach` is the exported constructor and degrades to a warning stub when the Kconfig symbol is off. Integration role is board-facing entry API; the main risk is lifetime/locking correctness of the externally provided mutex.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_common.c`
Contains one utility: `cxd2880_convert2s_complement`. It sign-extends an unsigned register field of arbitrary bit length into a host `int`, treating `bitlen == 0` or `>= 32` as passthrough. This helper is reused by monitor/tuning code for carrier offset, sampling offset, and RF level conversion. Risk is low but important: many measurement paths assume this conversion is correct, so mistakes here would corrupt derived metrics across the driver.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_common.h`
Common base header shared across the CXD2880 stack. It pulls in Linux integer/error/delay/bit/string helpers and declares `cxd2880_convert2s_complement`. This is the lowest-level dependency for most source files in the subset. Study note: the header is intentionally thin; most cross-file coupling happens through higher-level `io` and `tnrdmd` headers.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_devio_spi.c`
Implements the register-I/O backend over the driver’s abstract `cxd2880_spi` interface. `cxd2880_io_spi_read_reg` and `...write_reg` encode protocol opcodes differently for `CXD2880_IO_TGT_SYS` vs `..._DMD`, enforce 8-bit subaddress windows, and chunk reads/writes; writes are capped by `BURST_WRITE_MAX` at 128 bytes. `cxd2880_io_spi_create` wires these callbacks into a `struct cxd2880_io`. Risks: strict address/size assumptions, protocol magic values (`0x0a/0x0b/0x0e/0x0f`), and an asymmetry where writes reject sizes over 128 even though the loop supports chunking logic.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_devio_spi.h`
Header for the SPI-backed `cxd2880_io` constructor. It ties together `cxd2880_common.h`, `cxd2880_io.h`, `cxd2880_spi.h`, and `cxd2880_tnrdmd.h`, then exposes `cxd2880_io_spi_create`. Integration role is adapter-layer glue between transport and register abstraction. Study note: the dependency on `cxd2880_tnrdmd.h` is heavier than the prototype itself needs, suggesting compile-time coupling rather than a minimal interface boundary.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_dtv.h`
Defines generic DTV enums shared by DVB-T and DVB-T2 code: `enum cxd2880_dtv_sys` and `enum cxd2880_dtv_bandwidth`. Values encode bandwidth in MHz for most entries, with `1.7 MHz` as a special case. This header is used pervasively in tune/monitor interfaces and state tracking. Risk is low; it mainly standardizes mode selection and bandwidth-dependent arithmetic.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_dvbt.h`
Declares DVB-T-specific enums for constellation, hierarchy, code rate, guard interval, mode, and profile, plus the parsed TPS payload struct `cxd2880_dvbt_tpsinfo`. This is pure type/schema definition consumed by tuning and monitor code. Integration role is important because monitor paths decode raw register fields directly into these enums. Study note: reserved enum values are preserved explicitly, so callers should not assume every enum value is valid for higher-level logic.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_dvbt2.h`
Large DVB-T2 schema header defining profile/version/S1-S2 interpretations, guard/mode/bandwidth enums, PLP/L1 structures, and BB header decoding targets. It is the type backbone for DVB-T2 monitoring and tuning, especially `cxd2880_dvbt2_l1pre`, `...plp`, `...ofdm`, and `...bbheader`. Dependencies are purely structural but wide-ranging across `tnrdmd_dvbt2*.c`. Risk/study note: many enums include `UNKNOWN` and reserved values, which is necessary because the monitor code can surface incomplete or not-yet-validated raw states.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_integ.c`
Integration-layer helpers that sit above the raw `tnrdmd` core. `cxd2880_integ_init` performs two-phase initialization by calling `cxd2880_tnrdmd_init1`, polling `cxd2880_tnrdmd_check_internal_cpu_status` with a timeout, then finishing with `init2`; `cxd2880_integ_cancel` and `...check_cancellation` manipulate/read an atomic cancellation flag. This is the orchestration point for bring-up timing. Main risk is timeout sensitivity: it hardcodes a 500 ms init window and treats any unfinished internal CPU task as failure.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_integ.h`
Header for the integration layer. It exposes init/cancel/check APIs and timing constants such as `CXD2880_TNRDMD_WAIT_INIT_TIMEOUT`, `...WAIT_INIT_INTVL`, and `...WAIT_AGC_STABLE`. Dependencies are limited to `cxd2880_tnrdmd.h`. Study note: these constants govern user-visible tune/init responsiveness, so they are part of the driver’s operational policy rather than mere implementation detail.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_io.c`
Implements generic register-write helpers over `struct cxd2880_io`. `cxd2880_io_common_write_one_reg` wraps multi-write, `cxd2880_io_set_reg_bits` performs read-modify-write with masking, and `cxd2880_io_write_multi_regs` applies a sequence of `<addr,value>` pairs. This file is a central dependency because nearly every control path builds on these primitives. Risk: `cxd2880_io_set_reg_bits` assumes read/write callbacks are valid and bank selection is already handled by the caller.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_io.h`
Core I/O abstraction for the demod stack. It defines target selection (`SYS` vs `DMD`), a small `reg_value` pair, and `struct cxd2880_io` with function pointers for read/write operations plus transport metadata. This is the key decoupling layer between register logic and underlying SPI transport. Study note: bank handling is not abstracted here; callers explicitly program register `0x00` as a bank selector throughout the control code.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_spi.h`
Abstract SPI transport interface used below the `io` layer. `struct cxd2880_spi` provides `read`, `write`, and `write_read` callbacks plus a `user` backpointer and flags; `enum cxd2880_spi_mode` mirrors the four standard SPI modes. Integration role is to isolate Linux `spi_device` specifics from the rest of the demod stack. Risk is low, but the presence of an unused `read` callback in this subset shows the protocol is optimized around command+read and write-only operations.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_spi_device.c`
Linux SPI adapter implementing the abstract `cxd2880_spi` interface on top of `struct spi_device`. `cxd2880_spi_device_initialize` maps the driver’s SPI mode enum to kernel mode flags, sets speed/8-bit words, and runs `spi_setup`; `...create_spi` installs write and write-read callbacks. Errors from kernel SPI APIs are collapsed to `-EIO` or `-EINVAL`. Risk/study note: detailed transport error causes are lost, and there is no support for pure reads because the protocol apparently does not need them.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_spi_device.h`
Small wrapper header for the Linux SPI transport adapter. `struct cxd2880_spi_device` is just a `spi_device *`, and the two exported functions initialize bus parameters and populate a `struct cxd2880_spi`. This is a narrow boundary between kernel SPI plumbing and the protocol/backend layers. The `speedHz` parameter name differs from the `.c` file’s `speed_hz`, but behavior is obvious.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd.c`
This is the core control engine for CXD2880 bring-up, tuning, sleep transitions, configuration persistence, GPIO/interrupt access, and TS output control. It contains many register script tables plus layered helpers: `p_init*`, `rf_init*`, `x_tune*`, `x_sleep*`, `spll_reset`, `t_power_x`, `load_cfg_mem`, and `set_cfg_mem`; public entry points include create/init, common tune stages, `sleep`, config setters, GPIO/interrupt APIs, PID filter setup, and TS pin/output control. Dependencies span the entire visible stack: `io`, common helpers, DVB-T/T2 mode-specific functions, and monitor functions for CPU status. Main risks are concentrated here: extensive magic register programming, heavy state-machine preconditions, asymmetry between single/diversity flows, and a likely bug where `need_sub_setting` is initialized but never set, so some configs may never propagate to a diversity sub-device despite the recursion hook.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd.h`
Primary internal/public control header for the tuner/demod state machine. It defines chip IDs, state/diversity/clock/output/XTAL enums, interrupt bit masks, config IDs, GPIO modes, PID/LNA config structures, creation parameters, and the main `struct cxd2880_tnrdmd` state object with cached configuration memory and runtime state. It also declares the full control API and the `slvt_unfreeze_reg` macro complementing `slvt_freeze_reg`. Study note: this header encodes almost all policy/state invariants; many APIs require `SLEEP` or `ACTIVE` and explicitly reject `SUB` mode, so callers must respect lifecycle discipline.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_driver_version.h`
Static driver provenance metadata. It exposes version string `1.4.1 - 1.0.5` and release date `2018-04-25`. No code depends on it in the visible subset, but it is useful when correlating Sony reference drops or downstream backports. Risk is nil; its value is documentary.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt.c`
DVB-T-specific control logic layered atop the common tune/sleep helpers. `x_tune_dvbt_demod_setting` programs bandwidth- and clockmode-dependent demod coefficients and diversity-specific MRC settings; public APIs `...dvbt_tune1`, `...tune2`, `...sleep_setting`, and lock-check helpers manage the DVB-T lifecycle and state transitions. Dependencies include the common `tnrdmd` core and DVB-T monitor functions. Risks are typical for register-script code: many hard-coded coefficient tables, different behavior for single/main/sub modes, and profile selection only happening on the main path after both devices are programmed.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt.h`
Header for DVB-T tune control. It defines `struct cxd2880_dvbt_tune_param` and exposes tune/sleep/lock-check entry points. Integration role is simple: it is the mode-specific frontend used by higher layers once the common core exists. Study note: tune is explicitly split into stage 1 and stage 2, matching the hardware’s two-phase tune process.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt2.c`
DVB-T2-specific control logic, paralleling the DVB-T file but with more mode metadata and PLP handling. `x_tune_dvbt2_demod_setting` loads large bandwidth/clockmode parameter sets, `dvbt2_set_profile` selects BASE/LITE/ANY behavior, and public APIs handle tune stages, sleep behavior, lock checks, PLP selection, diversity FEF setup, and L1-post validity. Dependencies include common core plus DVB-T2 monitor helpers. Risks: more complex profile gating, explicit rejection of `PROFILE_ANY` in diversity-main mode, and several behaviors depend on whether L1-post is already valid.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt2.h`
Header for DVB-T2 mode control. It defines `enum cxd2880_tnrdmd_dvbt2_tune_info`, `struct cxd2880_dvbt2_tune_param`, the auto-PLP sentinel `CXD2880_DVBT2_TUNE_PARAM_PLPID_AUTO`, and exported tune/monitor-control helpers. Integration role is mode API definition. Study note: `tune_info` is present in the parameter struct but not updated in the visible implementation, so higher layers likely need additional paths to surface PLP validity issues.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt2_mon.c`
Large DVB-T2 monitoring module that reads frozen register snapshots and converts them into semantic measurements. It covers sync state, carrier offset, L1-pre/L1-post parsing, version/profile/ofdm/PLP/BB header extraction, data PLP error/change indicators, spectrum sense, SNR, packet error counts, sampling offset, QAM/code-rate, and SSI; many paths use `slvt_freeze_reg`/`slvt_unfreeze_reg` and fall back to the sub-device in diversity mode. Dependencies include common monitor helpers, DVB-T2 schemas, and `linux/int_log.h` for fixed-point logarithms. Main risks are register-validity timing and error semantics: many functions return `-EAGAIN` when the demod state has not matured enough, so callers must treat monitor reads as opportunistic rather than always-available.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt2_mon.h`
Prototype header for the DVB-T2 monitor suite. It mirrors the implementation surface and depends on `cxd2880_tnrdmd.h` plus the DVB-T2 schema header. Integration role is straightforward: it makes measurement/parsing helpers available to tune logic and upper layers. Study note: the interface is broad and relatively low-level, exposing raw demod concepts like L1 fields and BB headers directly.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt_mon.c`
DVB-T monitoring counterpart to the DVB-T2 monitor file. It implements sync-state reads, mode/guard parsing, carrier offset, TPS parsing, packet error counts, spectrum sense, SNR, sampling offset, and SSI, with `is_tps_locked` as a local validity gate and diversity fallback for several calls. Dependencies are the common monitor layer, DVB-T schemas, and `linux/int_log.h`. Risks/study notes: many calculations depend on a TPS-lock prerequisite rather than mere sync, and SSI is derived from TPS constellation/code-rate tables, so malformed or reserved TPS values are treated as invalid.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt_mon.h`
Header exporting the DVB-T monitor API. It covers status, offsets, TPS info, error counts, spectrum sense, SNR, sampling offset, and SSI for both single and diversity contexts. Integration role is similar to the DVB-T2 monitor header. The split between monitor headers and control headers keeps tune logic from embedding all decoding details directly.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_mon.c`
Common monitor helpers shared across standards. `cxd2880_tnrdmd_mon_rf_lvl` triggers an RF level measurement sequence through both DMD and SYS targets, validates internal CPU status registers, decodes an 11-bit signed value into dB*1000-ish units (`*125` scaling), and optionally applies a board-supplied compensation callback; it also exposes internal CPU status reads. Dependencies are only the common/core headers and I/O abstraction. Risk: RF level measurement is stateful and timing-sensitive, with multiple side-effecting register writes and a hard failure if CPU status bytes are nonzero.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_mon.h`
Header for common monitor primitives. It declares RF level and internal CPU status readers for both primary and diversity-sub contexts. This is a small but important dependency of the integration layer and standard-specific monitor code. Study note: the separation between “common monitor” and per-standard monitor mirrors the control-layer split and keeps standard-independent telemetry centralized.
