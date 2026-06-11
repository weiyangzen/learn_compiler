## `sources/bpf-next/drivers/media/dvb-frontends/cx24120.c`
- Purpose: DVB-S/S2 demod+tuner driver for Conexant CX24120/CX24118, exposing a `dvb_frontend` and translating DVB core operations into firmware command/I2C register sequences.
- Important symbols: `cx24120_state` caches current/next tuning, MPEG-output state, and DVBv5 stats; `cx24120_cmd` models firmware mailbox commands; large lookup tables map `{delivery system, modulation, FEC, pilot}` to firmware values and clock ratios.
- Configuration/deps: depends on `cx24120_config` from the header, Linux I2C, firmware loading, and DVB frontend property/stat APIs. Firmware name is hard-coded as `dvb-fe-cx24120-1.20.58.2.fw`.
- Integration role: `cx24120_attach()` probes revision, binds `cx24120_ops`, and later `init/set_frontend/tune/read_status` drive lock acquisition, clock programming, DiSEqC, voltage/tone, and stats collection.
- Risks: many magic registers/command payloads are undocumented; several writes ignore returned errors; `set_frontend()` writes `cmd.arg[6] = state->dcur.inversion` instead of the computed `inversion_val`, which looks suspicious against `cx24120_set_inversion()`; comments call out uncertain behavior around DiSEqC burst length, missing sleeps, and guessed SNR scaling.
- Study notes: follow the lifecycle `attach -> init -> set_frontend -> read_status`; the driver delays clock-ratio programming until lock, then re-enables MPEG output. Stats are accumulated in DVBv5 counters, while DVBv3-style `read_ber/read_snr/read_signal_strength/read_ucblocks` adapt from the cached stats.

## `sources/bpf-next/drivers/media/dvb-frontends/cx24120.h`
- Purpose: public attach/config header for the CX24120 frontend.
- Important symbols: `cx24120_initial_mpeg_config` carries opaque MPEG setup bytes; `cx24120_config` provides I2C address, crystal frequency, firmware callback, and max write size.
- Dependencies: includes DVB frontend and firmware headers; attach availability is gated by `CONFIG_DVB_CX24120`.
- Integration role: board drivers supply `request_firmware`, `xtal_khz`, MPEG init bytes, and optional I2C burst limit, then call `cx24120_attach()`.
- Risks/study notes: the firmware callback takes `char *name` rather than `const char *`; config fields are lightly typed and mostly hardware-specific, so caller correctness matters.

## `sources/bpf-next/drivers/media/dvb-frontends/cx24123.c`
- Purpose: DVB-S QPSK demod/tuner driver for CX24123/CX24109, including internal PLL/tuner programming and optional external tuner passthrough.
- Important symbols: `cx24123_state` stores demod/tuner programming words and cached tune state; `cx24123_AGC_vals` and `cx24123_bandselect_vals` encode tuner defaults by symbol rate and L-band frequency; `cx24123_regdata` is the demod init table.
- Configuration/deps: depends on `cx24123_config`, Linux I2C, DVB frontend ops, `asm/div64.h`, and module params `force_band` and `debug`.
- Integration role: `cx24123_attach()` probes chip revision, creates the frontend, and creates a child I2C adapter for tuner access when `dont_use_pll` is set. `set_frontend()` configures inversion/FEC/symbol rate, tunes the PLL or delegates to tuner ops, then resets acquisition.
- Risks: heavy use of hard-coded registers and undocumented formulas; several helper calls ignore error returns; `read_ber()` is explicitly not a true BER but a block/error proxy; lock detection differs depending on `dont_use_pll`, so integration with external tuners must be correct.
- Study notes: the internal tuning path is `cx24123_pll_calculate() -> cx24123_pll_writereg() -> cx24123_pll_tune()`. DiSEqC, tone, and voltage are implemented directly on demod registers rather than via firmware mailboxes.

## `sources/bpf-next/drivers/media/dvb-frontends/cx24123.h`
- Purpose: public configuration/attach header for the CX24123 frontend.
- Important symbols: `cx24123_config` supplies demod I2C address, TS callback, LNB polarity, external-tuner mode flag, and AGC callback.
- Dependencies: gated by `CONFIG_DVB_CX24123`; exports both `cx24123_attach()` and `cx24123_get_tuner_i2c_adapter()`.
- Integration role: board code chooses between internal PLL tuning and external tuner integration via `dont_use_pll`.
- Risks/study notes: config is callback-driven and board-specific; if `dont_use_pll` is set, the caller must provide working tuner ops or the driver will log that it has no tuner.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2099.c`
- Purpose: Sony CXD2099AR Common Interface controller driver implementing `dvb_ca_en50221` over I2C/regmap.
- Important symbols: `struct cxd` holds cached register state, CAM buffer mode state, read/write staging buffers, slot readiness, and the exported `dvb_ca_en50221` instance; `set_mode()` switches IO vs attribute memory; `cam_mode()` toggles CAM buffer mode.
- Configuration/deps: depends on `cxd2099_cfg`, Linux `i2c`, `regmap`, mutexes, waits/delays, and module param `buffermode`.
- Integration role: `cxd2099_probe()` allocates state, creates a simple 8-bit regmap, initializes hardware via `init()`, and returns the CA interface through `cfg->en`. Runtime methods implement EN50221 attribute memory, IO space, slot reset/shutdown, TS enable, polling, and optional buffered data transport.
- Risks: `init()` ignores the accumulated `status` and always returns `0`, so initialization failures can be masked; many read/write helpers trust the device-side protocol; buffer mode only works if `read_data/write_data` remain enabled.
- Study notes: the driver maintains its own interrupt-like polling state in `campoll()` and caches `lastaddress`/`regs[]` to reduce register traffic. `slot_reset()` and `slot_shutdown()` explicitly drain buffer-mode reads before reconfiguring the CAM.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2099.h`
- Purpose: minimal platform-data definition for the CXD2099AR driver.
- Important symbols: `cxd2099_cfg` provides bitrate, polarity, clock mode, max I2C chunk size, and an output pointer to the `dvb_ca_en50221` interface.
- Dependencies: only includes `dvb_ca_en50221.h`.
- Integration role: platform code populates this struct before I2C probe; probe writes back `*en`.
- Risks/study notes: this is old-style platform-data wiring; lifetime/ownership of `cfg->en` is external and must be valid through probe.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2820r.h`
- Purpose: public API/config header for the Sony CXD2820R demodulator.
- Important symbols: GPIO bitfield macros, TS mode constants, `cxd2820r_platform_data` for direct I2C-client probing, and `cxd2820r_config` for the legacy attach wrapper.
- Dependencies: DVB frontend plus `CONFIG_DVB_CXD2820R` gating.
- Integration role: callers either bind via normal I2C driver probing using `cxd2820r_platform_data` or use the legacy `cxd2820r_attach()` wrapper, which internally creates an I2C client.
- Risks/study notes: comments acknowledge mixed legacy/new binding paths; `attach_in_use` is explicitly private to the wrapper and not for board code.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2820r_c.c`
- Purpose: DVB-C Annex A mode implementation for the CXD2820R family.
- Important symbols: `cxd2820r_set_frontend_c()` programs mode-specific register tables, tuner IF frequency, and starts acquisition; `cxd2820r_read_status_c()` computes lock/strength/CNR/BER into DVBv5 stats.
- Dependencies: uses `cxd2820r_priv`, dual-regmap access, tuner callbacks `set_params` and `get_if_frequency`, and `intlog2()` for CNR calculation.
- Integration role: called by the core dispatcher when `delivery_system == SYS_DVBC_ANNEX_A`.
- Risks: tuning fails hard if the tuner lacks `get_if_frequency`; BER accumulation is stateful via `priv->ber_running` and `priv->post_bit_error`, so reset semantics matter; raw-to-dB conversions are formula-driven and chip-specific.
- Study notes: the register table only replays when switching into DVB-C from another delivery system, reducing churn on retunes.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2820r_core.c`
- Purpose: common CXD2820R core implementing probing, frontend op dispatch, GPIO handling, I2C gate control, and the legacy attach wrapper.
- Important symbols: `cxd2820r_wr_reg_val_mask_tab()` is the central register-table writer; `cxd2820r_search()` implements custom lock search and DVB-T/T2 fallback; `cxd2820r_probe()` sets up two regmaps via two I2C addresses/banks.
- Configuration/deps: depends on regmap ranged windows, optional GPIOLIB, and `cxd2820r_priv` helpers from T/T2/C modules.
- Integration role: exposes a single `dvb_frontend_ops` that dispatches to `*_t`, `*_t2`, or `*_c` implementations based on `dtv_property_cache.delivery_system`.
- Risks: `get_frontend()` dispatches on the cache’s `delivery_system`, not solely on `priv->delivery_system`; the search path mutates `c->delivery_system` when retrying DVB-T vs DVB-T2; GPIO setup has a split path depending on `CONFIG_GPIOLIB`.
- Study notes: this file is the architectural center. The legacy `cxd2820r_attach()` is just a wrapper that instantiates an I2C client and retrieves the frontend through probe-populated platform data.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2820r_priv.h`
- Purpose: private shared definitions/prototypes for CXD2820R mode modules.
- Important symbols: `cxd2820r_priv` stores two I2C clients/regmaps, frontend state, GPIO cache, BER accumulators, and `delivery_system/last_tune_failed`.
- Dependencies: pulls in DVB, `int_log`, regmap, math64, and optional GPIO support.
- Integration role: shared contract between `core`, `t`, `t2`, and `c` implementations.
- Risks/study notes: the header declares `cxd2820r_wr_regs()` twice, suggesting a cleanup issue; several prototypes (`wr_reg_mask`, `rd_regs`, etc.) are declared here but not shown in the provided code subset.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2820r_t.c`
- Purpose: DVB-T mode implementation for CXD2820R.
- Important symbols: bandwidth-specific parameter tables, `cxd2820r_set_frontend_t()` for mode programming and IF setup, `cxd2820r_read_status_t()` for lock/stat decoding, and `cxd2820r_get_frontend_t()` for reverse-mapping modulation/FEC/guard/transmission parameters.
- Dependencies: regmap bank 0, tuner `set_params/get_if_frequency`, and `intlog10()` for CNR.
- Integration role: selected by core for `SYS_DVBT`; provides tune settings suitable for zig-zag tuning (`step_size` and `max_drift` based on frontend step size).
- Risks: only 6/7/8 MHz bandwidths are accepted; raw parameter decodes have no default “unknown” assignments for some switch cases; BER counting is cumulative and restart-triggered through `priv->ber_running`.
- Study notes: status combines two independent observations (`sync` state and TS lock) into DVB frontend flags, similar to the DVB-C implementation.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2820r_t2.c`
- Purpose: DVB-T2 mode implementation for CXD2820R, including PLP selection.
- Important symbols: `cxd2820r_set_frontend_t2()` programs large mode-specific tables, IF frequency, bandwidth settings, and PLP filtering via `stream_id`; `cxd2820r_read_status_t2()` exposes signal/CNR/BER from T2-specific registers.
- Dependencies: regmap bank 0, tuner callbacks, and `intlog10()`-based CNR conversion.
- Integration role: used by core for `SYS_DVBT2`; `get_frontend_t2()` decodes transmission mode, guard interval, FEC, modulation, and inversion from live registers.
- Risks: only 5/6/7/8 MHz bandwidths are supported; `stream_id > 255` disables PLP filtering, so callers must know that special meaning; unlike T/C paths, BER here accumulates without an explicit restart command sequence in the same style.
- Study notes: the mode table is much denser than DVB-T and includes spec inversion, TS clock polarity, and T2-specific banks (`0x20xx`, `0x23xx`, etc.), making this a good entry point for understanding banked register addressing.

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2841er.c`
- Purpose: large multi-standard Sony demodulator driver covering DVB-S/S2, DVB-T/T2, DVB-C, and ISDB-T variants, with explicit power-state machines and many mode-specific register sequences.
- Important symbols: `cxd2841er_priv` stores frontend, two I2C slave addresses, config, state machine, selected system, xtal, flags, and stat timing; state transitions are encoded by helpers like `shutdown_to_sleep_*`, `sleep_*_to_active_*`, `active_*_to_sleep_*`; `cxd2841er_attach_*()` selects ops based on chip ID and requested family.
- Configuration/deps: depends on `cxd2841er_config`/private header, Linux I2C, DVB stats, `intlog10/intlog2`, math64, and many feature flags such as `CXD2841ER_ASCOT`, `CXD2841ER_TS_SERIAL`, `CXD2841ER_EARLY_TUNE`, `CXD2841ER_AUTO_IFHZ`, `CXD2841ER_USE_GATECTRL`.
- Integration role: exposes two frontend personalities, one for S/S2 and one for terrestrial/cable; coordinates tuner programming, retune-with-carrier-offset correction, DiSEqC/tone for satellite, and per-standard stat extraction.
- Risks: this file is register-script heavy and largely opaque; many helpers ignore intermediate I2C return codes and continue; some formulas are explicitly empirical or approximate; `cxd2841er_t_c_ops` is a mutable global struct whose `info.name`/`delsys` are rewritten during attach, which is fragile if multiple chip variants coexist.
- Study notes: architecture is state-machine driven. For any standard, first identify allowed source/target states, then the band-specific programming helper, then the common `tune_done()` and stats readers. The DVBv5 stats path is centralized in `cxd2841er_get_frontend()`, rate-limited to once per second after lock.
