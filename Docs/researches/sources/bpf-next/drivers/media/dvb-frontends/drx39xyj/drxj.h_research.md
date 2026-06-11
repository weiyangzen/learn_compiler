# Research: sources/bpf-next/drivers/media/dvb-frontends/drx39xyj/drxj.h

Source group: `group-002113-c8277f56f0c6`
Grouped report: `Docs/researches/groups/group-002113-c8277f56f0c6_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/drx39xyj/drxj.h`

Purpose: DRX-J-family demodulator private/public interface header. It defines DRXJ-specific config enums/structs, capability/state storage (`struct drxj_data`), command packaging (`struct drxjscu_cmd`), power/lock-state aliases, carrier-frequency offset constants, and small access/stringification macros used by the wider DRX driver stack.

Important symbols/configuration:
- Compile-time guard rejects illegal DAP transport configuration: `DRXDAP_SINGLE_MASTER == 0` combined with `DRXDAPFASI_LONG_ADDR_ALLOWED == 0`.
- `enum drxj_cfg_type` is the main config selector space, rooted at `DRXJ_CTRL_CFG_BASE` and covering AGC, pre-SAW, AFE gain, OOB, VSB, ATV, MPEG output, HW config, and low-power OOB settings.
- Per-feature config payloads include `drxj_cfg_agc`, `drxj_cfg_pre_saw`, `drxj_cfg_afe_gain`, `drxj_cfg_mpeg_output_misc`, `drxj_cfg_hw_cfg`, `drxj_cfg_oob_misc`, `drxj_cfg_atv_output`, `drxj_cfg_atv_agc_status`, etc.
- `struct drxj_data` is the central per-device extension block: capabilities, active standard/channel state, BER/RS measurement parameters, host interface timing, GPIO/UIO modes, IQM offsets, ATV coefficient shadows, QAM/VSB/ATV AGC and pre-SAW configs, version storage, OOB/MPEG/audio state, and pin-safe restore values.
- Integration constants include intermediate lock/power-mode aliases and analog-standard carrier offsets such as `DRXJ_NTSC_CARRIER_FREQ_OFFSET`, `DRXJ_PAL_SECAM_*`, and `DRXJ_FM_CARRIER_FREQ_OFFSET`.
- Helper macros: `DRXJ_ATTR_BTSC_DETECT(d)` reaches into extended audio state; `DRXJ_STR_OOB_LOCKSTATUS(x)` maps lock enums to text.

Dependencies:
- Directly depends on [`drx_driver.h`] and [`drx_dap_fasi.h`] for base types and enums such as `drx_standard`, `drx_modulation`, `drx_bandwidth`, `drx_mirror`, `drxuio_mode`, `drx_version`, `drx_aud_data`, and DAP transport macros.
- Uses kernel-style fixed-width types and `bool`, so ABI/layout depends on the included platform headers transitively provided by the driver stack.

Integration role:
- Acts as the schema layer between generic DRX control paths and DRXJ-specific implementation. Generic code can select a `drxj_cfg_type` and cast payloads to the matching config struct; runtime code stores persistent device state in `my_ext_attr` as `struct drxj_data`.
- Header suggests mixed digital/analog support: QAM/VSB/OOB/ATV/FM/NTSC/BTSC all share one extension state block, with shadow registers and per-standard settings preserved across control operations.

Risks:
- `struct drxj_data` is large and stateful; incorrect initialization or stale shadow values could affect unrelated modes.
- Several fields are typo-prone or duplicated semantically (`bit_reverse_mpeg_outout`, `disable_te_ihandling`), which increases maintenance risk.
- ABI/layout sensitivity: many structs may be passed across internal interfaces; changes in enum sizes or field order would be risky.
- OOB/lock state macros are raw numeric defines rather than typed enums, making misuse easier.
- Carrier-frequency offset constants are documented as caller-relevant when the tuner module is absent; wrong use would produce mistuning.

Study notes:
- Trace where `enum drxj_cfg_type` is switched on to understand which structs are set-only vs get-only.
- Follow allocation/attachment of `my_ext_attr` to confirm lifecycle and zero-init expectations for `struct drxj_data`.
- Compare `atv_top_equ*` shadows and `*_cfg_changed_flags` with register-write paths to see how deferred analog config updates are applied.
- Inspect audio code for `DRXJ_ATTR_BTSC_DETECT` and `aud_data` usage; this header exposes only the storage/access point, not semantics.
