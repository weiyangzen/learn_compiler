## `sources/bpf-next/sound/hda/codecs/ca0132_regs.h`
Purpose: pure register-map header for the Creative CA0132 HDA DSP/DMAC path. It defines address spaces, per-channel register offset formulas, bitfield masks, and address-range helpers for X/Y/UC/AUX memories.

Important symbols/configuration:
- Memory regions: `XRAM_*`, `YRAM_*`, `UC_*`, `AXRAM_*`, `AYRAM_*`.
- DSP control: `DSP_DBGCNTL_*` fields for exec/step/state.
- DMA engine: `DSPDMAC_*` families for config, offsets, transfer counts, IRQ counts, channel start/status/props/active bits.
- Range helpers: `X_RANGE_*`, `Y_RANGE_*`, `UC_RANGE`, plus offset helpers `X_OFF`, `AX_OFF`, `Y_OFF`, `AY_OFF`, `UC_OFF`.
- Size/end markers: `X_SIZE`, `Y_SIZE`, `AX_SIZE`, `AY_SIZE`, `UC_SIZE`, `X_END`, `Y_END`, `UC_END`, `INVALID_CHIP_ADDRESS`.

Dependencies/integration:
- No code logic beyond macros; intended to be consumed by CA0132 driver code that performs MMIO/register programming and memory-address validation.
- Assumes 32-bit register packing and channel increments of 4 bytes for memory-like regions.

Risks:
- Heavy use of arithmetic macros means callers can evaluate arguments multiple times.
- Range checks are hand-rolled and easy to misuse with bad `s==0` or overflowed address math.
- Many bitfields are magic hardware constants with no typed wrappers.

Study notes:
- Read this as a hardware ABI document: region bases, span calculations, then DMAC register layouts.
- `*_INST_OFFSET(_chan)` and `*_MASK` macros are the most reusable entry points for actual driver code.

## `sources/bpf-next/sound/hda/codecs/cirrus/Kconfig`
Purpose: Kconfig entry point for Cirrus Logic HDA codec support, covering CS420x, CS421x, and CS8409.

Important symbols/configuration:
- `SND_HDA_CODEC_CIRRUS` gates the Cirrus submenu.
- `SND_HDA_CODEC_CS420X` and `SND_HDA_CODEC_CS421X` default to `y`, but are only individually user-visible under `EXPERT`.
- `SND_HDA_CODEC_CS8409` selects both `SND_HDA_GENERIC` and `SND_HDA_SCODEC_COMPONENT`.
- Informational `comment` blocks warn about autoload expectations when codec code is modular but core HDA is built-in.

Dependencies/integration:
- All codec drivers rely on `SND_HDA_GENERIC`.
- CS8409 additionally depends on the side-codec component framework via `SND_HDA_SCODEC_COMPONENT`.

Risks:
- Split built-in/module combinations can surprise users; the comments indicate autoload edge cases rather than enforcing them.
- CS8409 has stricter integration requirements than the legacy Cirrus codecs.

Study notes:
- This file describes feature surfacing and link-time dependencies, not runtime behavior.
- The `EXPERT` gating suggests CS420x/CS421x are treated as default-safe generic selections.

## `sources/bpf-next/sound/hda/codecs/cirrus/Makefile`
Purpose: build wiring for the Cirrus codec subdirectory.

Important symbols/configuration:
- `subdir-ccflags-y += -I$(src)/../../common` adds a shared include path.
- Objects:
  - `snd-hda-codec-cs420x-y := cs420x.o`
  - `snd-hda-codec-cs421x-y := cs421x.o`
  - `snd-hda-codec-cs8409-y := cs8409.o cs8409-tables.o`
- Final module selection is driven by the matching `CONFIG_SND_HDA_CODEC_*` symbols.

Dependencies/integration:
- CS8409 is split between logic (`cs8409.c`) and large board/data tables (`cs8409-tables.c`).
- The common include path suggests shared HDA helper headers outside this directory.

Risks:
- Very little logic here; the main maintenance risk is object list drift if source files change.
- CS8409’s multi-object module means data/code coupling is cross-file by design.

Study notes:
- Useful for mapping Kconfig symbols to actual compilation units.
- Confirms `cs8409.h` is shared between both CS8409 source files.

## `sources/bpf-next/sound/hda/codecs/cirrus/cs420x.c`
Purpose: HDA codec driver for Cirrus CS4206/CS4207/CS4208 families, built on the generic HDA parser plus large Apple-oriented fixup tables.

Important symbols/configuration:
- `struct cs_spec` extends `hda_gen_spec` with GPIO/EAPD state, vendor widget NID, and SPDIF switch hook.
- Vendor coef helpers: `cs_vendor_coef_get/set`.
- Init paths:
  - `cs_init()` runs errata/coefficient verb sequences, generic init, GPIO programming, and input/digital coefficient setup.
  - `cs_parse_auto_config()` uses `snd_hda_parse_pin_defcfg()` and `snd_hda_gen_parse_auto_config()`, then forces ADC pin power when dynamic ADC switching is used.
- Jack/output behavior:
  - `cs_automute()` defers routing to generic code, then updates GPIO-backed EAPD for HP/speaker.
  - `init_input_coef()` and `init_digital_coef()` enable DMIC/SPDIF-related vendor-coef bits based on active pins.
- Fixup system:
  - Model IDs and PCI/SSID quirk tables map Apple hardware to pin tables and GPIO behaviors.
  - CS4208 has a separate fixup flow, including `cs4208_fixup_mac()` and a custom SPDIF mixer hook `cs4208_spdif_sw_put()`.

Dependencies/integration:
- Depends heavily on generic HDA helpers: fixups, auto-parser, jack unsolicited handling, PCM/control builders.
- Uses vendor processing widget NIDs `0x11` or `0x24` depending on chip.
- Registers as `module_hda_codec_driver(cs420x_driver)` with IDs for `0x10134206/07/08`.

Risks:
- Extensive board-specific magic pin tables and coef sequences are hard to validate without hardware.
- GPIO-based speaker/headphone control is sensitive to fixup ordering.
- CS4208 mutates mixer control callbacks at build time; fragile if control naming changes.

Study notes:
- The file is really two related drivers: CS420x and CS4208.
- The main architecture is “generic parser first, then board fixups and vendor coefficient patches.”

## `sources/bpf-next/sound/hda/codecs/cirrus/cs421x.c`
Purpose: HDA codec driver for Cirrus CS4210/CS4213, again layered on generic HDA parsing but with extra SPDIF detection, pinmux control, and speaker-boost exposure.

Important symbols/configuration:
- `struct cs_spec` adds `spdif_detect`, `spdif_present`, `sense_b`, vendor NID, and SPDIF switch hook.
- Coef helpers mirror `cs420x.c`.
- `cs_automute()` also drives `gen.master_mute` when SPDIF is present on `sense_b` systems.
- `cs4210_pinmux_init()` programs shared-function GPIO/DMIC/SENSE_B behavior via `CS421X_IDX_DEV_CFG`, and can disable the DMIC pin in pin config when muxed away.
- `parse_cs421x_digital()` enables unsolicited jack callbacks on digital output pins when supported.
- Custom control: `cs421x_speaker_boost_ctl` exposes vendor coef `CS421X_IDX_SPK_CTL`.
- Power management:
  - `cs421x_init()` runs vendor-init sequences, pinmux init, generic init, GPIO setup, and SPDIF automute sync.
  - `cs421x_suspend()` explicitly powers DAC/ADC down and sets `PDREF`.

Dependencies/integration:
- Relies on generic HDA parsing/control/PCM infrastructure plus HDA jack callbacks.
- `cs421x_probe()` selects fixups only for CS4210 layout, then parses config and installs speaker boost when speaker outputs exist.
- Registers codec IDs `0x10134210` and `0x10134213`.

Risks:
- Shared pinmux between GPIO, DMIC, and sense lines means board setup errors can silently disable microphone paths.
- SPDIF presence handling alters master mute semantics, which is easy to misread.
- Vendor init and A1 silicon errata sequences are opaque hardware workarounds.

Study notes:
- The file’s unique parts are pinmux policy and digital-output jack detection.
- Compare with `cs420x.c`: the surrounding generic HDA flow is similar, but CS421x has tighter multiplexing and suspend handling.

## `sources/bpf-next/sound/hda/codecs/cirrus/cs8409-tables.c`
Purpose: data-heavy companion file for the CS8409 bridge driver. It holds mixer templates, fixed-rate PCM descriptors, vendor-verb sequences, pin tables, I2C register init tables for sub-codecs, board quirk tables, and fixup tables.

Important symbols/configuration:
- Exports mixers: `cs42l42_dac_volume_mixer`, `cs42l42_adc_volume_mixer`.
- Exports fixed 48 kHz PCM descriptors: `cs42l42_48k_pcm_analog_playback/capture`.
- Board setup blobs:
  - `cs8409_cs42l42_init_verbs`, `cs8409_cs42l42_hw_cfg`, `cs8409_cs42l42_bullseye_atn`
  - `dolphin_init_verbs`, `dolphin_hw_cfg`
  - `cs8409_cdb35l56_four_init_verbs`, `cs8409_cdb35l56_four_hw_cfg`
- Sub-codec instances:
  - `cs8409_cs42l42_codec`
  - `dolphin_cs42l42_0`
  - `dolphin_cs42l42_1`
- Massive PCI quirk table `cs8409_fixup_tbl` and fixup dispatch table `cs8409_fixups`.

Dependencies/integration:
- Consumed directly by `cs8409.c` through `cs8409.h`.
- Uses `struct cs8409_i2c_param`, `struct cs8409_cir_param`, `struct sub_codec`, and HDA fixup types from the header.
- Fixup function pointers reference code defined in `cs8409.c`.

Risks:
- Hardware programming is encoded as long magic-number sequences with minimal abstraction.
- Static `struct sub_codec` instances are shared global objects; correctness depends on per-probe fields being rewritten safely.
- Quirk-table growth can make maintenance and board regression review difficult.

Study notes:
- Treat this file as declarative hardware configuration, not control flow.
- The best way to study it is per platform family: Bullseye/Warlock/Cyborg, Dolphin, then CDB35L56.

## `sources/bpf-next/sound/hda/codecs/cirrus/cs8409.c`
Purpose: runtime logic for the Cirrus CS8409 HDA bridge, including generic HDA auto-parse integration, vendor-coef access, CS42L42 companion-codec control over the bridge I2C bus, board fixups, jack-detect virtualization, and CS35L5x component binding.

Important symbols/configuration:
- Spec allocation: `cs8409_alloc_spec()` initializes `hda_gen_spec`, I2C mutex, delayed work for clock shutdown, and keeps a back-pointer to `codec`.
- Bridge register access: `cs8409_vendor_coef_get/set`.
- I2C engine:
  - Clock gating: `cs8409_enable_i2c_clock()`, `cs8409_disable_i2c_clock()`, delayed worker.
  - Transactions: `cs8409_i2c_wait_complete()`, `cs8409_set_i2c_dev_addr()`, `cs8409_i2c_set_page()`, `cs8409_i2c_read/write/bulk_read/bulk_write()`.
- Generic HDA integration:
  - `cs8409_parse_auto_config()` mirrors the standard generic parse path and powers dynamic ADCs.
  - `cs8409_build_controls()` and `cs8409_init()` run generic builders plus fixup hooks.
- CS42L42 control:
  - Volume callbacks `cs42l42_volume_info/get/put`, muting helper `cs42l42_mute()`.
  - PCM hooks mute/unmute DAC/ADC around prepare/cleanup.
  - Jack detect pipeline: `cs42l42_enable_jack_detect()`, `cs42l42_run_jack_detect()`, `cs42l42_manual_hs_det()`, `cs42l42_jack_unsol_event()`.
  - Power sequencing: `cs42l42_resume()` and `cs42l42_suspend()`.
- Board/platform fixups:
  - `cs8409_cs42l42_fixups()` for single-CS42L42 systems.
  - `dolphin_fixups()` for dual-CS42L42 systems.
  - `cs8409_cdb35l56_four_autodet_fixup()` for CS35L54/56/57 component-managed amp setups.
- Verb interception:
  - `cs8409_cs42l42_exec_verb()` and `dolphin_exec_verb()` synthesize `GET_PIN_SENSE` results for remote-jack pins.
- Driver entry: `cs8409_probe()`, `cs8409_unsol_event()`, `cs8409_cs42l42_suspend()`, module registration for codec `0x10138409`.

Dependencies/integration:
- Depends on `cs8409.h`, the data tables file, generic HDA framework, Linux workqueue/mutex/poll helpers, ACPI/I2C/SPI helpers, and side-codec component manager APIs.
- Integration style is hybrid: HDA codec front-end plus remote companion codecs behind a vendor-controlled I2C bridge.
- `spec->exec_verb` and `spec->unsol_event` are override points layered on top of core HDA behavior.

Risks:
- I2C clock lifetime is concurrency-sensitive; comments acknowledge race windows between delayed disable and active transactions.
- Global `sub_codec` objects from `cs8409-tables.c` are reused and mutated per codec instance.
- Jack state is virtualized via intercepted verbs and GPIO-based unsolicited events, so mis-synchronization can break user-visible detect state.
- The file contains many board-specific magic sequences and hardcoded GPIO assumptions.

Study notes:
- The key architectural idea is that CS8409 is mostly a bridge; user-facing audio/jack behavior lives in remote codecs.
- Follow the fixup lifecycle in order: `PRE_PROBE` sets topology, `PROBE` adds controls/hooks, `INIT` performs hardware bring-up, `BUILD` may trigger first jack detection.

## `sources/bpf-next/sound/hda/codecs/cirrus/cs8409.h`
Purpose: shared declarations for the CS8409 bridge driver and its table file.

Important symbols/configuration:
- Enumerates all bridge pin NIDs in `enum cs8409_pins`.
- Enumerates vendor coefficient indices in `enum cs8409_coefficient_index_registers`, including I2C/SPI control registers and ASP/PFE controls.
- Defines board constants for Bullseye/Warlock/Cyborg and Dolphin, including GPIO masks, pin aliases, and I2C addresses.
- Core data structures:
  - `struct cs8409_i2c_param`
  - `struct cs8409_cir_param`
  - `struct sub_codec`
  - `struct cs8409_spec`
- Exposes externs for mixer templates, PCM descriptors, fixup tables, init sequences, hardware config tables, and fixup functions.

Dependencies/integration:
- Pulls in HDA core/generic headers, workqueue support, `sound/cs42l42.h`, and side-codec component support.
- This header is the contract between `cs8409.c` and `cs8409-tables.c`.

Risks:
- Large enums are used as hardware register/pin identities; off-by-one or reordered entries would be ABI-breaking for the implementation.
- `struct sub_codec` and `struct cs8409_spec` pack both hardware state and runtime state, so lifecycle discipline matters.

Study notes:
- Read this first before `cs8409.c`; it names the bridge topology and the runtime model.
- `CS42L42_VOL_*` offsets explain how mixer `private_value` encodes channel/volume storage.

## `sources/bpf-next/sound/hda/codecs/cm9825.c`
Purpose: HDA codec driver for C-Media CM9825, with generic HDA parsing plus custom power-state verb sequences, delayed unsolicited-jack handling, and a notable subsystem-specific `GENE_TWL7` variant.

Important symbols/configuration:
- `struct cmi_spec` stores generic-spec state, per-state verb tables, delayed works for HP/lineout/input jack handling, jack-detect-capable NIDs, and subsystem quirk.
- Verb tables:
  - Standard D0/D3 init/shutdown: `cm9825_std_d0_verbs`, `cm9825_std_d3_verbs`.
  - HP insert/remove behavior: `cm9825_hp_present_verbs`, `cm9825_hp_remove_verbs`.
  - `GENE_TWL7`-specific D0/D3 and playback start/stop sequences.
- Unsolicited handling:
  - `cm9825_setup_unsol()` installs jack callbacks where detection is supported.
  - `hp_callback()` blocks immediate reports and schedules delayed work.
  - Delayed workers call `cm9825_update_jk_plug_status()` or apply HP-specific verb sequences before reporting.
- Playback hook: `cm9825_playback_pcm_hook()` toggles `GENE_TWL7` playback start/stop verbs.
- Power lifecycle:
  - `cm9825_suspend()` cancels pending work and writes D3 verbs.
  - `cm9825_resume()` restores either standard or `GENE_TWL7` configuration.

Dependencies/integration:
- Uses generic HDA auto-parser and generic controls/PCM builders.
- Driver behavior is selected entirely by `codec->core.subsystem_id`, with `QUIRK_GENE_TWL7_SSID` receiving much more explicit routing/configuration.
- Registers a single codec ID `0x13f69825`.

Risks:
- Hardware behavior relies on opaque vendor verbs and timing delays.
- Delayed jack handling intentionally blocks reports temporarily; bugs here can desync user-visible jack state.
- `GENE_TWL7` path hardcodes pin config and connect selectors, so it is highly board-specific.

Study notes:
- The driver is more state-machine-like than a plain generic codec: jack events can trigger extra analog reconfiguration.
- Compare the standard and `GENE_TWL7` verb tables to see what the special platform needed beyond baseline init.

## `sources/bpf-next/sound/hda/codecs/cmedia.c`
Purpose: minimal generic HDA codec driver for C-Media CMI8888/CMI9880 variants.

Important symbols/configuration:
- `cmedia_probe()` allocates a plain `hda_gen_spec`, parses pin default config, runs generic auto-config, and for CMI8888 optionally adds a manual “Headphone Amp Playback Volume” control on NID `0x10`.
- `is_cmi8888` is inferred from `id->vendor_id == 0x13f68888`.
- For CMI8888, `spec->out_vol_mask = (1ULL << 0x10)` excludes the headphone-boost widget from generic output-volume selection.

Dependencies/integration:
- Entirely built on the generic HDA parser/control/PCM infrastructure.
- No custom init, suspend, or fixup logic beyond the extra control.
- Registers IDs for `0x13f68888`, `0x13f69880`, and `0x434d4980`.

Risks:
- Very little driver-specific safety net; success depends on generic parser compatibility with the codec’s pin config.
- The manual headphone control assumes pin `0x10` is a headphone output when defcfg says so.

Study notes:
- This is a good “generic HDA patch driver” baseline to contrast against the much more specialized Cirrus/Conexant files.
- The main custom logic is just excluding one widget from generic volume handling and re-exposing it explicitly.

## `sources/bpf-next/sound/hda/codecs/conexant.c`
Purpose: large Conexant HDA codec driver family covering many codec IDs with generic HDA parsing plus extensive fixups for EAPD, headset/headphone mic handling, mute LEDs, dock layouts, OLPC XO DC-input mode, and board-specific pin configs.

Important symbols/configuration:
- `struct conexant_spec` extends `hda_gen_spec` with EAPD tracking, parse flags, OLPC XO state, LED GPIO state, and a special flag for `cx11880/sn6140`.
- EAPD support:
  - `cx_auto_parse_eapd()` collects EAPD-capable pins.
  - `cx_auto_turn_eapd()` and `cx_auto_vmaster_hook()` control them.
  - `cx_auto_vmaster_mute_led()` reuses EAPD for a mute LED on some systems.
- LED GPIO support:
  - `cxt_setup_mute_led()`, `cxt_update_gpio_led()`, `cxt_gpio_mute_update()`, `cxt_gpio_micmute_update()`.
- Headset/headphone-mic logic:
  - `cxt_fixup_headphone_mic()` and `cxt_fixup_headset_mic()` alter parser flags and install hooks.
  - `cxt_update_headset_mode()` switches merged-mode behavior based on selected input path.
  - `cx_fixup_headset_recog()` / `cx_process_headset_plugin()` / `cx_update_headset_mic_vref()` handle vendor-specific headset detection on CX11880/SN6140.
- OLPC XO path:
  - DC mode and bias are exposed as custom mixer controls.
  - `olpc_xo_update_mic_pins()` and `olpc_xo_capture_hook()` coordinate routing and recording LED behavior.
- Large fixup infrastructure:
  - Many `cxt_fixups[]` entries mix pin tables, verbs, function hooks, and ACPI LED helpers.
  - Separate quirk/model tables exist for `cxt5045`, `cxt5047`, `cxt5051`, and `cxt5066` families.
- Probe path:
  - `cx_probe()` chooses family behavior by vendor ID, picks matching fixups, parses pins with `spec->parse_flags`, optionally adds beep controls, runs generic auto-config, and enables `sync_write` on some buses.

Dependencies/integration:
- Depends on generic HDA parser, jack framework, beep framework, mute/micmute LED helpers, and included helper sources `helpers/thinkpad.c` and `helpers/ideapad_hotkey_led.c`.
- `spec->gen` hooks are used heavily: automute, capture sync, mic autoswitch, PCM capture hook, vmaster mute hook.
- Registers a broad device table spanning CX20xxx/CX20xxx-style codecs and newer CX11880/SN61xx parts.

Risks:
- This file carries a very large amount of board-specific policy and historical quirks; regression surface is high.
- Many behaviors are implemented through raw vendor verbs and magic pin NIDs.
- Included helper `.c` files increase coupling and make local reasoning harder.
- Some runtime behavior depends on subtle ordering between fixups, generic parse, and init hooks.

Study notes:
- The driver’s pattern is “generic parser plus family-specific fixups,” but the fixup layer is the real logic center.
- Start by tracing `cx_probe()`, then inspect the specific fixup family relevant to a given codec/vendor ID.
