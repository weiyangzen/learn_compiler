# Chunk Research: chunk_b565d8b93984_0002

Source path: `sources/linux/sound/hda/codecs/ca0132.c`
Line range: 9232-10093

## Scope Note

This chunk starts inside `ca0132_mmio_init_sbz()` and then covers the final initialization, configuration, probe, lifecycle, PCM/control dispatch, codec ops, and module registration logic for the CA0132 HDA codec driver. The function prologue and SBZ/R3D/ZxR MMIO address/data tables for the opening lines are outside this range, so the first visible block is a continuation of earlier code.

## APIs And Entry Points

- `ca0132_mmio_init_ae5(struct hda_codec *codec)` writes AE-5/AE-7 PCI MMIO initialization registers through `spec->mem_base`, using `ca0113_mmio_init_address_ae5` and `ca0113_mmio_init_data_ae5`.
- `ca0132_mmio_init(struct hda_codec *codec)` dispatches MMIO setup by quirk: SBZ/R3D/ZxR use the SBZ-style helper; AE-5 uses the AE-5 helper; AE-7 is not explicitly included here despite AE-7-specific handling inside `ca0132_mmio_init_ae5()`.
- `ae5_register_set(struct hda_codec *codec)` performs AE-5/AE-7 register programming after power management is active: 8051 direct writes, PLL/PMU writes, region2 byte/long writes, and CA0113 MMIO command writes.
- `ca0132_alt_init(struct hda_codec *codec)` is the alternate-card pre-DSP initialization branch for SBZ, R3DI, R3D, AE-5, AE-7, and ZxR.
- `ca0132_init(struct hda_codec *codec)` is the main codec `.init` implementation for non-DBPro CA0132 devices.
- `dbpro_init(struct hda_codec *codec)` is the reduced initialization path for ZxR DBPro.
- `ca0132_free(struct hda_codec *codec)` and `dbpro_free(struct hda_codec *codec)` are device-specific cleanup paths.
- `ca0132_config(struct hda_codec *codec)` fills static per-quirk topology fields in `struct ca0132_spec`, including DACs, ADCs, pins, digital I/O, unsolicited jack tags, and maximum playback channels.
- `ca0132_prepare_verbs(struct hda_codec *codec)` assigns base chip/desktop verb tables and allocates `spec->spec_init_verbs`.
- `sbz_detect_quirk(struct hda_codec *codec)` refines an initially detected SBZ PCI quirk into SBZ, ZxR, or ZxR DBPro using codec subsystem IDs.
- `ca0132_codec_probe()`, `ca0132_codec_remove()`, `ca0132_codec_build_controls()`, `ca0132_codec_build_pcms()`, `ca0132_codec_init()`, and `ca0132_codec_suspend()` are the HDA codec-ops wrappers that allocate state, choose DBPro versus full CA0132 paths, and connect this implementation to the HDA core.
- `ca0132_codec_ops`, `snd_hda_id_ca0132`, `ca0132_driver`, and `module_hda_codec_driver(ca0132_driver)` register the driver for HDA codec ID `0x11020011`.

## Control Flow

The visible opening lines finish the SBZ-style MMIO initialization helper. It writes a two-entry quirk-specific temporary register pair, then selects either ZxR-specific or default SBZ-style data and writes the remaining MMIO data to addresses indexed by `cur_addr`.

`ca0132_mmio_init_ae5()` initializes AE-5-family PCI MMIO state. AE-7 receives two early writes to offset `0x1c`, shares most AE-5 table writes, but overrides table index 21, offset `0x20c`, with `0x00800001`. AE-5 receives a final write to offset `0x1c`. `ca0132_mmio_init()` dispatches this setup only for R3D/SBZ/ZxR and AE-5; other quirks fall through.

`ae5_register_set()` is called from `ca0132_init()` only for AE-5 and AE-7. AE-7 gets an extra PLL/PMU write and different initial byte values. The routine writes the first three entries as bytes from `tmp`, writes address entries 3 through 11 as bytes from `ca0132_ae5_register_set_data`, writes the remaining entries as 32-bit values, forces `0x20c`, and then sends different MMIO command sequences for AE-7 versus AE-5. AE-5 additionally sends command `(0x48, 0x07, 0x83)` at the end.

`ca0132_alt_init()` runs after base verbs and before DSP download on alternate-function devices. Every alternate path first clears extra precision volume verbs via `ca0132_alt_vol_setup()`. SBZ, R3D, AE-5, AE-7, and ZxR write chip and desktop init verb sequences; R3DI writes chip init only and a direct chip-control verb. Several quirks also initialize GPIO, set DSP status, or run quirk-specific pre-DSP helpers.

`ca0132_init()` is the main startup sequence. It first handles re-entry when `spec->dsp_state` is already `DSP_DOWNLOADED`: if `dspload_is_loaded()` fails, it marks a reload and restarts DSP download; if it succeeds, SBZ runs a startup memory check and initialization returns early. For a real initialization pass, it resets `dsp_state` unless a prior failure is latched, invalidates the cached chip address, optionally performs PCI MMIO init, enters a power-management scope, performs AE-5-family register setup, initializes internal params/flags, writes base verbs, runs alt init when enabled, downloads the DSP, refreshes widget capabilities, applies quirk-specific default controls, initializes outputs and inputs, runs legacy chip verbs for non-alt devices, sets SBZ GPIO after defaults, writes spec init verbs, selects the active output and input path, syncs jack reports, and reapplies PlayEnhancement after a DSP reload.

`ca0132_config()` is called during probe before pin parsing. It first initializes DAC IDs and `multiout`, setting `max_channels` to 2 for legacy devices and 6 for alternate-function devices. It then applies quirk-specific pin configuration tables, and a second switch fills topology fields for each quirk. At the end, if the selected headphone unsolicited tag supports presence detection and the default pin config does not disable it, it enables `VNID_HP_ASEL` in `spec->vnode_lswitch` so headphone/speaker auto-detect starts enabled.

`ca0132_codec_probe()` is the construction path. It allocates `struct ca0132_spec`, stores it in `codec->spec`, picks fixups, optionally refines SBZ into ZxR/DBPro, sets codec stream behavior flags, initializes DSP state and mixer count, selects mixer tables and display names by quirk, sets `use_alt_controls`, `use_alt_functions`, and `use_pci_mmio`, maps PCI BAR 2 when required, assigns base verb pointers, initializes delayed jack work, initializes the chip mutex/state through `ca0132_init_chip()`, configures topology, allocates spec verbs, parses auto pin config, and registers unsolicited jack callbacks. Any error after allocation calls `ca0132_codec_remove()` for cleanup.

The wrapper ops route DBPro to its specialized init/free/control/PCM builders and every other quirk to the full CA0132 path. Suspend only cancels delayed headphone work; resume/reinit behavior is primarily handled by `ca0132_init()`.

## State And Data Mutations

- `spec->mem_base` is dereferenced for MMIO writes in this chunk; it is set by `pci_iomap()` during probe when `spec->use_pci_mmio` is true.
- `spec->dsp_state` is initialized to `DSP_DOWNLOAD_INIT`, protected from automatic retry when `DSP_DOWNLOAD_FAILED`, promoted by `ca0132_download_dsp()` outside this chunk, and checked for early-return behavior on re-init.
- `spec->dsp_reload` is set when a previously downloaded DSP is no longer loaded and later cleared after `ca0132_pe_switch_set()`.
- `spec->curr_chip_addx` is reset to `INVALID_CHIP_ADDRESS` before initialization to invalidate cached chip I/O addressing.
- `spec->mixers[0]`, `spec->num_mixers`, `use_alt_controls`, `use_alt_functions`, `use_pci_mmio`, and codec names are assigned in probe based on the final quirk.
- `spec->dacs`, `spec->adcs`, `spec->out_pins`, `spec->input_pins`, `spec->num_outputs`, `spec->num_inputs`, `shared_*` fields, `unsol_tag_*` fields, `dig_out`, `dig_in`, and `multiout` fields are assigned in `ca0132_config()`.
- `spec->chip_init_verbs`, `spec->desktop_init_verbs`, `spec->base_init_verbs`, `spec->base_exit_verbs`, and allocated `spec->spec_init_verbs` connect probe-time configuration to init/free-time verb emission.
- `spec->vnode_lswitch[VNID_HP_ASEL - VNODE_START_NID]` may be set during config based on pin capabilities.
- `spec->unsol_hp_work` is initialized in probe, cancelled in suspend and free, and scheduled by callbacks defined outside this chunk.
- `codec->fixup_id` may be rewritten by `sbz_detect_quirk()` and by the PCI MMIO failure fallback.
- `codec->pcm_format_first` and `codec->no_sticky_stream` are set during probe.

## Dependencies

This chunk depends heavily on Linux HDA core APIs: `snd_hda_pick_fixup()`, `snd_hda_apply_pincfgs()`, `snd_hda_parse_pin_def_config()`, `snd_hda_sequence_write()`, `snd_hda_codec_write()`, `snd_hda_jack_detect_enable_callback()`, `snd_hda_jack_report_sync()`, PCM/control builder APIs, power helpers, codec ops registration, and module macros.

Hardware access dependencies include `writel()`, `writeb()`, optional `pci_iomap()`/`pci_iounmap()`, `chipio_*()` helpers, `ca0113_mmio_command_set*()`, and `ca0113_mmio_gpio_set()`.

Internal helpers defined in earlier chunks are central dependencies: alternate output/input selection, default setup routines, DSP download and load checks, startup check, pre-DSP setup helpers, GPIO helpers, init flag/parameter helpers, output/input initialization, unsolicited callback setup helpers, control builders, PCM builders, exit routines, and DBPro-specific power shutdown.

This chunk also depends on many tables and constants defined outside the range: quirk tables/model names, pin config tables, HDA verb arrays, MMIO address/data arrays, mixer/control arrays, virtual node IDs, effect IDs, DSP state values, and the shape of `struct ca0132_spec`.

## Risks And Edge Cases

- `ca0132_mmio_init()` contains AE-7-specific code only inside `ca0132_mmio_init_ae5()`, but the dispatcher does not call that helper for `QUIRK_AE7`. If no earlier/later chunk handles AE-7 MMIO init separately, AE-7 may skip this initialization despite the dedicated AE-7 branches.
- Probe maps PCI MMIO and, on failure, sets `codec->fixup_id = QUIRK_NONE` but leaves the already selected mixer/name/alt flags from the original quirk until later flow reaches config. This fallback may create partially inconsistent state unless later non-PCI macros or config paths fully neutralize it.
- `ca0132_config()` assigns `out_pins[2]` and `out_pins[3]` for several desktop quirks while leaving `num_outputs = 2`; those extra pins are likely used by alternate surround selection rather than the generic init loop, but this relies on cross-chunk alternate output code.
- Some quirk cases do not set both `dig_out` and `dig_in`. Because `struct ca0132_spec` is zero-allocated this is safe, but adding stack/static reuse would break the assumption.
- `dbpro_free()` does not call `snd_hda_power_up()`/`snd_hda_power_down()` around DBPro shutdown writes, unlike `ca0132_free()`. This may be intentional due to the DBPro path, but power-state expectations are cross-chunk/HDA-core dependent.
- `ca0132_prepare_verbs()` allocates two `hda_verb` entries and relies on zero allocation for the terminator. The commented historical entries use indexes beyond the allocation and must remain comments.
- The main init path calls `init_output()` on `cfg->dig_out_pins[0]` and `init_input()` on `cfg->dig_in_pin` even when corresponding digital NIDs may be zero for some quirks. The behavior depends on `init_output()`/`init_input()` tolerating zero NIDs or on auto config supplying sane defaults.
- The early return from `ca0132_init()` when DSP is already loaded skips reapplying pin/output/input setup. This is intentional for startup suspend/resume churn, but regressions are possible if HDA core invokes `.init` in contexts where non-DSP state also needs restoration.
- `ca0132_codec_probe()` error cleanup calls `ca0132_codec_remove()` even if failure occurs before all fields are initialized. Zero allocation makes most branches safe, but cleanup helpers must tolerate partially initialized state.
- MMIO sequences contain many undocumented magic values and ordering-sensitive writes. The comments state uncertainty for `ae5_register_set()`, so future refactors need hardware validation.

## Unresolved Cross-Chunk References

- The opening lines are the tail of `ca0132_mmio_init_sbz()`. Its local variable setup and the SBZ/ZxR/R3D address/data table definitions are outside this chunk and are required to validate `cur_addr`, array sizes, and MMIO bounds.
- `ca0132_alt_select_out()`, `ca0132_alt_select_in()`, `ca0132_select_out()`, and `ca0132_select_mic()` determine how topology fields assigned here become active routing.
- `ca0132_download_dsp()`, `dspload_is_loaded()`, `ca0132_download_dsp_images()`, and `sbz_dsp_startup_check()` define the actual DSP state transitions used by the init re-entry logic.
- `ca0132_init_params()`, `ca0132_init_flags()`, and all quirk default setup routines define the default mixer/effect values that this chunk applies during initialization.
- Exit helpers such as `sbz_exit_chip()`, `zxr_exit_chip()`, `r3d_exit_chip()`, `ae5_exit_chip()`, `ae7_exit_chip()`, `r3di_gpio_shutdown()`, and `ca0132_exit_chip()` are called here but implemented earlier.
- Control and PCM builders used by wrapper functions are defined earlier and determine the user-visible ALSA controls/streams exposed from the state configured here.
- `ca0132_setup_unsol()` and its callbacks are outside the probe tail in terms of behavior; they determine how `unsol_tag_hp`, `unsol_tag_front_hp`, and `unsol_tag_amic1` react to jack events after probe.
- `ca0132_init_chip()` initializes lower-level chip I/O state before `ca0132_config()` and `ca0132_prepare_verbs()`, but its exact mutex/cache behavior is outside this chunk.
