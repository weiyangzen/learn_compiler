## `sources/bpf-next/sound/soc/samsung/speyside.c`
- Purpose: ASoC machine driver for the Speyside board, wiring Samsung I2S, a WM0010 DSP path, WM8996 main codec, WM9081 aux amp, and WM1250 baseband into one `snd_soc_card`.
- Key symbols: `MCLK_AUDIO_RATE` is fixed at `512 * 48000`; `speyside_set_bias_level()`/`_post()` switch WM8996 between 32.768 kHz standby and FLL-driven audio clocking; `speyside_get_micbias()` and `speyside_set_polarity()` select MICB1 vs MICB2 based on jack polarity.
- Dependencies/integration: relies on codec APIs from `wm8996.h`/`wm9081.h`, DAPM widgets/routes for headset/speaker/mics, GPIO lookup-table plumbing for `"hp-sel"`, and three DAI links (`CPU-DSP`, `DSP-CODEC`, `Baseband`).
- Risks/study notes: global jack state (`speyside_hpsel_gpio`, `speyside_jack_polarity`, `speyside_headset`) assumes one card instance; bias callbacks hardcode `dai_link[1]` as WM8996; board-file-era GPIO mapping is brittle and documented as depending on fixed offsets.

## `sources/bpf-next/sound/soc/samsung/tm2_wm5110.c`
- Purpose: Exynos TM2 machine driver around WM5110, handling primary audio, voice, Bluetooth, optional HDMI, external speaker amp, and GPIO-backed mic bias.
- Key symbols: `struct tm2_machine_priv` stores the WM5110 component, active SYSCLK target, and mic-bias GPIO; `tm2_start_sysclk()`/`tm2_stop_sysclk()` drive FLL1 and SYSCLK; `tm2_aif1_hw_params()` and `tm2_aif2_hw_params()` choose clock rates from sample-rate families; `tm2_hdmi_hw_params()` configures CPU DAI BCLK divider.
- Dependencies/integration: device-tree driven via `model`, `audio-routing`, `audio-amplifier`, `audio-codec`, and `i2s-controller`; late probe initializes AIF clocks and speaker amp PDM channel/TDM settings; registers a small component exposing external DAIs `"Voice call"` and `"Bluetooth"`.
- Risks/study notes: runtime behavior depends heavily on DT phandle ordering and `num_codecs`; `tm2_pm_complete()` restarts SYSCLK unconditionally; sample-rate support is explicitly whitelisted and returns `-EINVAL` outside narrow sets.

## `sources/bpf-next/sound/soc/samsung/tobermory.c`
- Purpose: Simpler ASoC machine driver for the Tobermory board using a single WM8962 codec link plus jack detection and DAPM routing.
- Key symbols: global `sample_rate` is updated in `tobermory_hw_params()` and reused by `tobermory_set_bias_level()` to start the codec FLL at `sample_rate * 512`; `_set_bias_level_post()` switches back to 32.768 kHz MCLK and stops the FLL in standby.
- Dependencies/integration: one Samsung I2S <-> WM8962 DAI link, fixed widget/route graph for headphone/speaker/AMIC/DMIC, and `wm8962_mic_detect()` hookup via `tobermory_late_probe()`.
- Risks/study notes: global `sample_rate` is card-wide state and not per-stream; headset jack pin masks look suspicious because `"Headphone"` is registered with `SND_JACK_MICROPHONE` rather than a headphone/lineout bit; bias callbacks hardcode `dai_link[0]`.

## `sources/bpf-next/sound/soc/sdca/Kconfig`
- Purpose: Kconfig entry point for the SoundWire SDCA stack, splitting core library support, optional HID/IRQ/FDL helpers, and class/class-function drivers.
- Key symbols/config: `SND_SOC_SDCA` is the base tristate and selects `AUXILIARY_BUS`; `SND_SOC_SDCA_CLASS` depends on `SOUNDWIRE`, `ACPI`, HID visibility, and pulls in FDL/HID/IRQ plus `REGMAP_SOUNDWIRE`; `SND_SOC_SDCA_CLASS_FUNCTION` selects `REGMAP_SOUNDWIRE_MBQ`.
- Dependencies/integration: the optional booleans gate object inclusion in the Makefile and allow the core library to build without every higher-level feature.
- Risks/study notes: `SND_SOC_SDCA_OPTIONAL` provides “built-in or absent” semantics for downstream users; HID dependency expressions are nontrivial and matter for linkability when `HID` is modular or built-in.

## `sources/bpf-next/sound/soc/sdca/Makefile`
- Purpose: Build manifest for SDCA core, class driver, and class-function driver.
- Key symbols/config: `snd-soc-sdca-y` always includes parsing, device registration, regmap, ASoC, and UMP pieces; `sdca_hid.o`, `sdca_interrupts.o`/`sdca_jack.o`, and `sdca_fdl.o` are gated by the optional Kconfig booleans.
- Dependencies/integration: `snd-soc-sdca.o` is the shared library used by the class drivers; `snd-soc-sdca-class.o` and `snd-soc-sdca-class-function.o` build separately on top.
- Risks/study notes: feature partitioning matches symbol namespaces in the C files, so unresolved symbol issues would usually trace back to these config-conditioned object lists.

## `sources/bpf-next/sound/soc/sdca/sdca_asoc.c`
- Purpose: Core translator from parsed SDCA DisCo metadata into ASoC objects: DAPM widgets/routes, mixer controls, DAI drivers, stream constraints, and `hw_params` register programming helpers.
- Key symbols: `sdca_asoc_count_component()` sizes allocations; `sdca_asoc_populate_dapm()`/`_controls()`/`_dais()` materialize entities into ASoC structures; helpers like `entity_parse_*()` map SDCA entity types to widget kinds and routing semantics; `sdca_asoc_hw_params()` writes cluster, clock, and usage selections.
- Dependencies/integration: consumes `struct sdca_function_data` produced by the parser and uses range/query helpers from `sdca_functions.c`; exported symbols are the main API used by `sdca_class_function.c`.
- Risks/study notes: many paths assume DisCo metadata is internally consistent and fail hard on missing controls/ranges; several comments call out incomplete support, notably clock selectors and multi-dataport mappings; dynamic control/widget creation depends on careful pre-counting, so mismatches between count and populate logic are a key maintenance hazard.

## `sources/bpf-next/sound/soc/sdca/sdca_class.c`
- Purpose: Top-level SoundWire SDCA class driver that binds to supported SDW slaves, creates a device regmap, waits for attach, allocates IRQ infrastructure, and registers per-function auxiliary devices.
- Key symbols: `class_sdw_probe()` sets up `struct sdca_class_drv`, cache-only device regmap, runtime PM, and deferred `boot_work`; `class_wait_for_attach()` gates communication on `SDW_SLAVE_ATTACHED`; `class_boot_work()` allocates IRQ handling and calls `sdca_dev_register_functions()`.
- Dependencies/integration: plugs into the SoundWire bus through `sdw_driver`, exposes shared state in `sdca_class_drv`, and uses `sdca_device.c`, `sdca_interrupts.c`, and `sdca_function_device.c`.
- Risks/study notes: initialization is asynchronous via workqueue, so later consumers rely on PM/attach ordering; device regmap marks most registers volatile/precious except interrupt masks, making cache behavior important across suspend/resume.

## `sources/bpf-next/sound/soc/sdca/sdca_class.h`
- Purpose: Shared internal header for SDCA class/core-function coordination.
- Key symbols: `struct sdca_class_drv` holds the parent device, device-level regmap, `sdw_slave`, parsed function array, allocated IRQ info, a shared regmap mutex, an init-serialization mutex, boot work, attach completion, and an `attached` flag.
- Dependencies/integration: included by both `sdca_class.c` and `sdca_class_function.c`; the `init_lock` is specifically used to serialize function boot/resume initialization.
- Risks/study notes: this is the cross-layer contract for synchronization; changes here directly affect suspend/resume and multi-function concurrency behavior.

## `sources/bpf-next/sound/soc/sdca/sdca_class_function.c`
- Purpose: Auxiliary-bus driver for an individual SDCA function, combining function-specific regmap setup, function boot/init/FDL, dynamic ASoC component/DAI registration, IRQ population, and SoundWire stream hookup.
- Key symbols: `class_function_probe()` locates the matching parsed function, parses full DisCo metadata, builds regmap defaults/constants, optionally installs jack support, calls `sdca_asoc_populate_component()`, boots the function, and registers the component; `class_function_sdw_ops` bridges PCM startup/hw_params/free to SDCA helpers and SoundWire stream APIs.
- Dependencies/integration: depends on the parent `sdca_class_drv`, uses parser/regmap/FDL/IRQ/jack helpers from the core library, and binds only to declared function types in `class_function_id_table`.
- Risks/study notes: boot and runtime resume both manipulate function status, FDL, cache sync, and IRQ enablement under `init_lock`; the code assumes one parsed function per auxiliary device type match and currently supports only single-port SDW mappings.

## `sources/bpf-next/sound/soc/sdca/sdca_device.c`
- Purpose: Small device-level helper library for SDCA metadata and platform quirks.
- Key symbols: `sdca_lookup_interface_revision()` reads firmware property `mipi-sdw-sdca-interface-revision`; `sdca_lookup_swft()` fetches the ACPI `SWFT` table; `sdca_device_quirk_match()` dispatches to quirk predicates for RT712_VB detection and Dell-specific function-type patch suppression.
- Dependencies/integration: used before or during class probe/function parsing to seed `slave->sdca_data` and gate compatibility behavior in `sdca_functions.c`.
- Risks/study notes: quirk logic is platform-specific and keyed off DMI plus device IDs/interface revisions; missing revision leaves the field at zero, which upstream code treats as undefined/invalid.

## `sources/bpf-next/sound/soc/sdca/sdca_fdl.c`
- Purpose: Implements SDCA File Download (FDL): reset handling, firmware file selection, UMP transfer, interrupt-driven FDL state machine, and timeout/recovery paths.
- Key symbols: `sdca_reset_function()` writes `FUNCTION_ACTION`; `sdca_fdl_sync()` waits for function FDL completion via completions on FDL interrupts; `sdca_fdl_process()` owns the host/device handshake around `FDL_STATUS`; `fdl_load_file()` chooses ACPI SWF vs disk firmware and sends it with `sdca_ump_write_message()`.
- Dependencies/integration: tied to `sdca_interrupts.c` for FDL owner IRQs, `sdca_ump.c` for message transport, and `sdca_function_data.fdl_data` parsed from DisCo/SWFT.
- Risks/study notes: firmware resolution order is “ACPI SWFT, then SKU-specific disk file, then generic disk file”; timeout/error handling resets the function and disables/cancels remaining FDL work; several flows assume valid FDL metadata and matching interrupts are present.

## `sources/bpf-next/sound/soc/sdca/sdca_function_device.c`
- Purpose: Registers each parsed SDCA function as an `auxiliary_device` so that per-function drivers can bind independently.
- Key symbols: `sdca_dev_register()` allocates `struct sdca_dev`, assigns `auxdev->name` from the function descriptor, assigns an `ida`-backed instance ID, then performs `auxiliary_device_init()`/`_add()`; `sdca_dev_unregister_functions()` tears them down.
- Dependencies/integration: called by the class driver once the parent SDW device is ready; function descriptors come from `slave->sdca_data.function[]`.
- Risks/study notes: release path owns both `ida_free()` and `kfree(sdev)`; registration failure after some functions were added leaves cleanup to the caller path, so partial-registration behavior matters.

## `sources/bpf-next/sound/soc/sdca/sdca_function_device.h`
- Purpose: Internal wrapper type for SDCA auxiliary devices.
- Key symbols: `struct sdca_dev` embeds `struct auxiliary_device` plus `struct sdca_function_data`; `auxiliary_dev_to_sdca_dev()` is the container helper.
- Dependencies/integration: only supports the function-device management layer; no policy, just object layout.
- Risks/study notes: storing `sdca_function_data` inside the auxiliary wrapper means lifetime and ownership need to stay aligned with auxiliary-device teardown.

## `sources/bpf-next/sound/soc/sdca/sdca_functions.c`
- Purpose: Main DisCo parser for SDCA functions, translating ACPI/fwnode properties into `sdca_function_data`, entities, controls, routes, clusters, init tables, filesets, and helper lookup functions.
- Key symbols: `sdca_lookup_functions()` discovers function descriptors; `sdca_parse_function()` drives full parsing; `find_sdca_entity_*()` families parse specialized entity metadata; `find_sdca_control_*()` derive labels, widths, datatypes, ranges, defaults, reset values, and volatility; exported lookup helpers (`sdca_selector_find_control()`, `sdca_id_find_cluster()`, etc.) underpin later layers.
- Dependencies/integration: consumes ACPI/fwnode DisCo data plus platform quirks from `sdca_device.c`, optionally adds HID devices through `sdca_hid.c`, and feeds the entire rest of the SDCA stack.
- Risks/study notes: this file is schema-heavy and correctness depends on property names, shape, and endian decoding; function-type patching preserves compatibility with pre-0x0801 SDCA revisions unless a quirk disables it; label-based entity resolution is used for some connections, so ambiguous prefixes are a potential subtlety.

## `sources/bpf-next/sound/soc/sdca/sdca_hid.c`
- Purpose: Minimal HID transport glue for SDCA HIDE entities, allowing HID descriptors from DisCo to surface as Linux HID devices and input reports.
- Key symbols: `sdca_add_hid_device()` allocates and registers a `hid_device` on `BUS_SDW`; `sdca_hid_process_report()` claims UMP ownership, reads the HIDTX message, returns ownership to device, and injects the report with `hid_input_report()`.
- Dependencies/integration: relies on parsed HID descriptors/report descriptors in `entity->hide`, UMP helpers for transport, and IRQ dispatch from `sdca_interrupts.c`.
- Risks/study notes: `raw_request` GET/SET report support is stubbed out, so only input-report style usage is implemented here; bad report descriptor size is rejected before HID registration/parsing.

## `sources/bpf-next/sound/soc/sdca/sdca_interrupts.c`
- Purpose: Shared SDCA interrupt framework built on `regmap_irq`, mapping SDCA control interrupt positions to threaded handlers for function status, jack detect, HID, and FDL.
- Key symbols: `sdca_irq_allocate()` creates the regmap IRQ chip; `sdca_irq_populate_early()` registers pre-card FDL IRQs; `sdca_irq_populate()` registers function/component IRQs; handlers delegate to `sdca_fdl_process()`, `sdca_hid_process_report()`, and `sdca_jack_process()`.
- Dependencies/integration: central coordination point between device-level IRQ chip, parsed controls’ `interrupt_position`, per-function components, and feature helpers.
- Risks/study notes: IRQ ownership is per-function but stored in one device-wide `sdca_interrupt_info`; duplicate-position handling is “first requester wins”; PM behavior is delicate, especially the special-case FDL path that may run during system resume without ordinary runtime-PM waits.

## `sources/bpf-next/sound/soc/sdca/sdca_jack.c`
- Purpose: SDCA jack-detection support that maps GE selected/detected mode state into DAPM routing updates and `snd_soc_jack` reports.
- Key symbols: `sdca_jack_process()` handles DETECTED_MODE IRQs, lazily finds the associated selected-mode kcontrol, updates the mux/DAPM state, and emits control notifications; `sdca_jack_report()` translates terminal types into `SND_JACK_*` bitmasks.
- Dependencies/integration: depends on GE ranges parsed from DisCo, per-interrupt `jack_state` allocated by `sdca_jack_alloc_state()`, and ASoC card/component state.
- Risks/study notes: selected-mode kcontrol lookup is name-based (`"<entity label> Selected Mode"` style), so naming consistency matters; if no kcontrol exists it writes the selected mode register directly and still reports jack state.

## `sources/bpf-next/sound/soc/sdca/sdca_regmap.c`
- Purpose: Regmap policy/helpers for SDCA function registers: readability/writability/volatility/deferrable checks, MBQ sizing, default-constant population, and cache priming.
- Key symbols: `sdca_regmap_readable()`/`writeable()` gate access based on entity/control lookup, CN membership, mode, and access layers; `sdca_regmap_populate_constants()` emits DisCo constants and reset defaults as `reg_default`s; `sdca_regmap_write_defaults()` writes default/fixed controls and pre-reads nonvolatile state.
- Dependencies/integration: used by the class-function driver when constructing SoundWire regmaps and restoring/cacheing function state.
- Risks/study notes: address resolution hinges on `SDW_SDCA_CTL_*` decoding into parsed entities/controls; reset values are treated like constants for cache seeding; nonvolatile controls without explicit defaults are read once to make them cache-available while runtime suspended.

## `sources/bpf-next/sound/soc/sdca/sdca_ump.c`
- Purpose: Helper layer for SDCA UMP message buffers, including ownership checks, buffer reads/writes, and timeout work scheduling.
- Key symbols: `sdca_ump_get_owner_host()` and `sdca_ump_set_owner_device()` implement ownership transitions; `sdca_ump_read_message()`/`write_message()` validate offset/length against the parsed UMP range and perform raw regmap transfers; timeout helpers wrap delayed work scheduling/cancelation.
- Dependencies/integration: used by FDL and HID flows, with message-buffer geometry coming from parsed control ranges.
- Risks/study notes: only direct UMP mode is supported for writes; callers must enforce correct host/device ownership protocol, this file does not recover from misuse beyond returning errors.

## `sources/bpf-next/sound/soc/sdw_utils/Kconfig`
- Purpose: Single config knob for SoundWire machine-driver helper utilities.
- Key symbols/config: `SND_SOC_SDW_UTILS` is a tristate with no extra dependencies expressed here.
- Dependencies/integration: toggles the helper library built in `sdw_utils/Makefile`.
- Risks/study notes: dependency constraints are effectively deferred to individual source files and whatever selects this symbol.

## `sources/bpf-next/sound/soc/sdw_utils/Makefile`
- Purpose: Build manifest for the SoundWire machine-driver helper library.
- Key symbols/config: `snd-soc-sdw-utils-y` aggregates generic helpers plus codec/vendor-specific glue for Realtek, Cirrus, Maxim, TI, bridges, amps, and SDCA jack helpers.
- Dependencies/integration: produces one `snd-soc-sdw-utils.o` library gated by `CONFIG_SND_SOC_SDW_UTILS`.
- Risks/study notes: this is a broad utility bucket; link-time availability of helpers depends entirely on this symbol, not on more granular per-codec toggles in this directory.

## `sources/bpf-next/sound/soc/sdw_utils/soc_sdw_bridge_cs35l56.c`
- Purpose: Sidecar bridge helper for systems that pair a CS42L43 codec with left/right CS35L56 smart amps over an ASP link.
- Key symbols: `asoc_sdw_bridge_cs35l56_asp_init()` adds bridge speaker widgets/routes, limits volume per amp prefix, and programs codec/CPU TDM slots and sysclks; `bridge_dai_template` defines the fixed codec-to-codec link; `*_count_sidecar()`/`*_add_sidecar()`/`*_spk_init()` integrate with a generic machine-card builder.
- Dependencies/integration: keyed off `ctx->mc_quirk & SOC_SDW_SIDECAR_AMPS`; uses `name_prefix` configuration for `"AMPL"` and `"AMPR"` and external helper `asoc_sdw_cs35l56_volume_limit()`.
- Risks/study notes: slot and clocking assumptions are hardcoded to 48 kHz, 4x16-bit slots, and specific component names (`"cs42l43-codec"`, `"spi-cs35l56-left/right"`), so portability is low.

## `sources/bpf-next/sound/soc/sdw_utils/soc_sdw_cs42l42.c`
- Purpose: Generic machine-driver helper for CS42L42 headset integration on SoundWire systems.
- Key symbols: `cs42l42_map` adds DAPM connectivity for headphone and headset mic; `asoc_sdw_cs42l42_rtd_init()` appends component naming, creates a multi-button headset jack, assigns Linux input keycodes, and calls `snd_soc_component_set_jack()`.
- Dependencies/integration: uses `struct asoc_sdw_mc_private` scratch state (`sdw_headset`) from the generic machine-card framework.
- Risks/study notes: helper assumes the card exposes `"Headphone"` and `"Headset Mic"` endpoints and that one shared headset jack object is appropriate for the card.

## `sources/bpf-next/sound/soc/sdw_utils/soc_sdw_cs42l43.c`
- Purpose: Generic helper set for CS42L43 headset, speaker, and DMIC paths, plus optional CS35L56 bridge integration.
- Key symbols: `asoc_sdw_cs42l43_hs_rtd_init()` creates the jack, maps buttons, and selects `CS42L43_SYSCLK_SDW`; `asoc_sdw_cs42l43_spk_rtd_init()` adds speaker routes and enforces `CS42L43_SPK_VOLUME_0DB`; `asoc_sdw_cs42l43_spk_init()` increments amp count and chains to the CS35L56 sidecar helper.
- Dependencies/integration: expects `asoc_sdw_mc_private` and generic card endpoints like `"Headphone"`, `"Headset Mic"`, `"Speaker"`, and `"DMIC"`; uses the bridge helper for sidecar amps.
- Risks/study notes: speaker volume limiting is policy embedded in the helper; multiple init paths append to `card->components`, so repeated usage assumes consistent lifetime/order of those strings.
