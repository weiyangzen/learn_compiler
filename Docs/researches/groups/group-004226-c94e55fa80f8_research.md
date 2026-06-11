## `sources/bpf-next/sound/hda/common/sysfs.c`
Purpose: exposes HD-audio codec state and limited mutation hooks through sysfs, plus a text patch parser when reconfiguration/patch loading is enabled.

Important symbols/configuration:
- Read-only accounting/info attrs: `power_on_acct`, `power_off_acct`, `vendor_id`, `subsystem_id`, `revision_id`, `afg`, `mfg`, `vendor_name`, `chip_name`, `modelname`, `init_pin_configs`, `driver_pin_configs`.
- Under `CONFIG_SND_HDA_RECONFIG`, write paths exist for IDs/names, `init_verbs`, `hints`, `user_pin_configs`, and action attrs `reconfig`/`clear`.
- Exported helpers: `snd_hda_get_hint`, `snd_hda_get_bool_hint`, `snd_hda_get_int_hint`, `snd_hda_load_patch`, `snd_hda_sysfs_init`, `snd_hda_sysfs_clear`.

Dependencies:
- ALSA HDA core types like `struct hda_codec`, `snd_array_*`, `snd_hda_codec_reset`, `device_reprobe`, `snd_card_register`.
- Heavy use of `codec->user_mutex` to serialize sysfs-backed mutable arrays.
- Patch loader support is gated by `CONFIG_SND_HDA_PATCH_LOADER`.

Integration role:
- Bridges user/kernel tuning for codec pin configs, init verbs, and hints.
- Patch parser maps `[codec]`, `[verb]`, `[pincfg]`, `[hint]`, etc. to the same internal mutators used by sysfs stores.
- `snd_hda_dev_attr_groups` is the attribute group published by codec devices.

Risks:
- `get_line_from_fw()` calls `remove_trail_spaces(buf)` after advancing `buf` to the string terminator, so trailing-space stripping appears ineffective on the actual line buffer.
- Store handlers directly overwrite codec fields without validation beyond parse success; reconfiguration correctness depends on later reprobe/reset.
- `parse_hints()` caps entries at `MAX_HINTS`, but replacement frees only `hint->key`; `hint->val` relies on shared allocation layout.

Study notes:
- The `struct hda_hint` design intentionally stores `val` inside the same allocation as `key`.
- `guard(mutex)`/`scoped_guard` patterns are used throughout for lock lifetime safety.

## `sources/bpf-next/sound/hda/controllers/Kconfig`
Purpose: defines selectable HDA controller frontends.

Important symbols/configuration:
- `SND_HDA_INTEL`: PCI Intel/compatible controller, selects `SND_HDA` and `SND_INTEL_DSP_CONFIG`.
- `SND_HDA_TEGRA`: Tegra platform controller, selects `SND_HDA` and `SND_HDA_ALIGNED_MMIO`.
- `SND_HDA_CIX_IPBLOQ`: CIX platform controller, depends on `ARCH_CIX || COMPILE_TEST`, selects `SND_HDA` and aligned MMIO.
- `SND_HDA_ACPI`: ACPI-described platform controller, selects `SND_HDA`.

Dependencies:
- Mix of PCI, ACPI, and architecture-specific platform dependencies.

Integration role:
- Build-time entry point deciding which controller implementation objects are linked.

Risks:
- `SND_HDA_INTEL` additionally selects DSP-config logic, so probe behavior is coupled to Intel DSP arbitration code.
- Tegra/CIX explicitly require aligned MMIO helpers, reflecting controller register access constraints.

Study notes:
- Help text confirms module names: `snd-hda-intel`, `snd-hda-tegra`, `snd-hda-cix-ipbloq`, `snd-hda-acpi`.

## `sources/bpf-next/sound/hda/controllers/Makefile`
Purpose: builds the controller-specific modules.

Important symbols/configuration:
- Object groupings: `snd-hda-intel-y := intel.o`, `snd-hda-tegra-y := tegra.o`, `snd-hda-cix-ipbloq-y := cix-ipbloq.o`, `snd-hda-acpi-y := acpi.o`.
- `subdir-ccflags-y += -I$(src)/../common` exposes shared local headers.
- `CFLAGS_intel.o := -I$(src)` is needed for local tracepoint include generation.

Dependencies:
- Kconfig symbols `CONFIG_SND_HDA_*`.

Integration role:
- Wires controller implementations into distinct kernel modules.

Risks:
- `intel.o` has a custom include path specifically for tracepoints; trace header generation is sensitive to include layout.

Study notes:
- This file is the manifest of which `.c` files produce controller modules; there is no multi-object decomposition besides the single-source modules.

## `sources/bpf-next/sound/hda/controllers/acpi.c`
Purpose: platform-driver wrapper for HDA controllers described via ACPI resources rather than PCI.

Important symbols/configuration:
- `struct hda_acpi` embeds `struct azx`, `struct snd_card`, mapped regs, and async `probe_work`.
- Optional match-time customization via `struct hda_data { short_name, long_name, flags }`.
- Power management uses `SYSTEM_SLEEP_PM_OPS`; runtime PM is not implemented here.

Dependencies:
- Platform device resource helpers: `platform_get_irq`, `devm_platform_get_and_ioremap_resource`, `devm_request_irq`.
- Shared HDA controller helpers: `azx_bus_init`, `azx_init_streams`, `azx_alloc_stream_pages`, `azx_init_chip`, `azx_probe_codecs`, `azx_codec_configure`.

Integration role:
- Creates an ALSA card, initializes the generic `azx` controller state, then probes/configures codecs in deferred work.
- ACPI match table currently special-cases NVIDIA IDs with `AZX_DCAPS_CORBRP_SELF_CLEAR`.

Risks:
- `hda_acpi_probe_work()` returns on failures without freeing the card; cleanup relies on later device removal/free path.
- Probe is async via workqueue, so consumers must tolerate partially created but not yet registered cards.
- `hda->data` may be an all-zero devm allocation if no ACPI `driver_data` is supplied; defaults are intentionally minimal.

Study notes:
- Good minimal example of reusing `struct azx` without PCI-specific setup.

## `sources/bpf-next/sound/hda/controllers/cix-ipbloq.c`
Purpose: platform HDA controller driver for CIX IPBLOQ hardware.

Important symbols/configuration:
- `struct cix_ipbloq_hda` adds reset/clock handles around embedded `struct azx`.
- Defaults: `CIX_IPBLOQ_JACKPOLL_DEFAULT_TIME_MS`, `CIX_IPBLOQ_POWER_SAVE_DEFAULT_TIME_MS`.
- Sets controller quirks: polling mode, `not_use_interrupts`, aligned MMIO, fixed DMA stop delay, and an address offset `CIX_IPBLOQ_SKY1_ADDR_HOST_TO_HDAC_OFFSET`.

Dependencies:
- Platform reset/clock frameworks, reserved memory, runtime PM.
- Shared `azx_*` controller helpers and HDA bus helpers.

Integration role:
- Initializes transport resources, creates the ALSA card/controller, powers hardware via runtime PM, then probes codecs and enables default power save.
- Uses standard IRQ handler `azx_interrupt` but also disables command/response interrupt usage internally.

Risks:
- `dma_set_mask_and_coherent()` return value is ignored.
- Runtime resume asserts and deasserts reset every time; failures after clock enable do not unwind clocks.
- `chip->bus.core.polling_mode = 1` plus `not_use_interrupts = 1` indicate nonstandard command/response flow; latency/CPU cost likely trades off against broken interrupt behavior.

Study notes:
- This driver is a useful example of a controller that reuses `azx` but overrides bus behavior heavily for SoC-specific constraints.

## `sources/bpf-next/sound/hda/controllers/intel.c`
Purpose: primary PCI HDA controller driver covering Intel and many compatible vendors/chipsets, with large quirk, PM, and probe policy surface.

Important symbols/configuration:
- Module params govern probing and runtime behavior: `model`, `position_fix`, `bdl_pos_adj`, `probe_mask`, `probe_only`, `jackpoll_ms`, `single_cmd`, `enable_msi`, `patch`, `beep_mode`, `dmic_detect`, `ctl_dev_id`, `power_save`, `pm_blacklist`, `power_save_controller`, `align_buffer_size`, `snoop`.
- Driver-type enum (`AZX_DRIVER_*`) and `AZX_DCAPS_*` capability macros encode chipset-specific behavior.
- Key exported/internal flows: `azx_create()`, `azx_first_init()`, `azx_probe_continue()`, PM hooks, IRQ position handling, VGA-switcheroo integration, and huge `azx_ids[]` PCI table.

Dependencies:
- PCI core, runtime/system PM, DMI/ACPI, i915 component hooks, vga_switcheroo, HDA core/controller helpers, optional patch firmware loading.
- Tracepoints defined via `intel_trace.h`.

Integration role:
- Central “policy layer” atop generic HDA core: chooses DMA/addressing/IRQ/snoop quirks, negotiates DSP-vs-HDA ownership on Intel systems, creates/probes codecs, and manages power/runtime behavior after registration.
- Supports delayed probing, retry loops (`AZX_DCAPS_RETRY_PROBE`), and GPU/display power coordination.

Risks:
- Very large quirk surface; behavior depends on a combination of PCI IDs, DMI tables, module params, and controller capability flags.
- `azx_probe_continue()` performs many staged operations; early failures free the card while deferred work and external subsystem interactions must remain synchronized.
- Position handling is heuristic-heavy (`azx_position_ok`, delayed IRQ work, `bdl_pos_adj`) and codec/runtime timing bugs are masked rather than eliminated.
- Conditional paths around i915 binding and vga_switcheroo can leave devices intentionally probed-but-disabled.

Study notes:
- Read in layers: params/quirks, creation/init, IRQ path, PM path, probe continuation, then PCI ID mapping.
- `driver_caps` is the main cross-cutting control plane; many branches key off it rather than direct vendor checks.

## `sources/bpf-next/sound/hda/controllers/intel.h`
Purpose: private per-device state wrapper for the Intel PCI controller driver.

Important symbols/configuration:
- `struct hda_intel` embeds `struct azx` and adds deferred probe work, IRQ pending work, completion for probe synchronization, global card list linkage, vga_switcheroo flags, and `probe_retry`.

Dependencies:
- `hda_controller.h` for `struct azx`.

Integration role:
- Carries Intel-specific asynchronous/probe bookkeeping that generic `struct azx` does not include.

Risks:
- Multiple single-bit flags (`probe_continued`, `init_failed`, `freed`, etc.) encode lifecycle state; correctness depends on callers respecting transition order.

Study notes:
- Useful map for understanding `container_of(chip, struct hda_intel, chip)` sites in `intel.c`.

## `sources/bpf-next/sound/hda/controllers/intel_trace.h`
Purpose: tracepoint definition header for Intel controller PM lifecycle events.

Important symbols/configuration:
- Declares event class `hda_pm` with field `dev_index`.
- Instantiates `azx_suspend`, `azx_resume`, `azx_runtime_suspend`, `azx_runtime_resume`.

Dependencies:
- Linux tracepoint infrastructure and `struct azx`.

Integration role:
- Consumed by `intel.c` via `#define CREATE_TRACE_POINTS` to emit PM traces.

Risks:
- Only captures card index; debugging deeper PM issues still requires surrounding logs/state.

Study notes:
- `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE intel_trace` explain the Makefile include-path special case.

## `sources/bpf-next/sound/hda/controllers/tegra.c`
Purpose: platform HDA controller driver for NVIDIA Tegra SoCs.

Important symbols/configuration:
- `struct hda_tegra_soc` encodes per-SoC reset/clock topology and quirks (`has_hda2hdmi`, `input_stream`, `always_on`, `requires_init`).
- `struct hda_tegra` embeds `struct azx`, bulk resets/clocks, regs, and deferred probe work.
- `power_save` module param exists under `CONFIG_PM`.

Dependencies:
- Platform resources, reset/clock bulk APIs, runtime PM, OF matching, aligned MMIO support in shared HDA core.
- Shared `azx_*` helpers for stream/chip/codec lifecycle.

Integration role:
- SoC-specific wrapper that initializes Tegra front-end registers (`hda_tegra_init()`), then uses generic HDA probe/configure/register steps.
- OF match data selects reset/clock handling and workarounds for Tegra30/194/234/264.

Risks:
- Probe work returns silently on failure, leaving cleanup to later device teardown.
- Runtime resume has different behavior depending on `chip->running`; reset/clock sequencing is subtle.
- Tegra194 SDO override and Tegra234 input-stream workaround directly patch register-derived capabilities.

Study notes:
- Good case study in adapting `azx` to non-PCI register windows and SoC-specific capability misreporting.

## `sources/bpf-next/sound/hda/core/Kconfig`
Purpose: core build/config switches for generic HDA support, optional i915/component plumbing, and Intel DSP arbitration helpers.

Important symbols/configuration:
- `SND_HDA_CORE` selects `REGMAP`.
- `SND_HDA_I915` selects `SND_HDA_COMPONENT`.
- `SND_HDA_EXT_CORE` selects `SND_HDA_CORE`.
- `SND_INTEL_DSP_CONFIG` selects ACPI/NHLT/SoundWire ACPI helpers.
- `SND_INTEL_BYT_PREFER_SOF` is a policy knob for Bay/Cherry Trail DSP driver choice.

Dependencies:
- Mostly silent/internal booleans or tristates, with Intel ACPI coupling.

Integration role:
- Controls which core pieces are compiled and whether Intel platforms get DSP-selection logic.

Risks:
- Intel probe behavior in `intel.c` depends on `SND_INTEL_DSP_CONFIG`; this is not just a library toggle.

Study notes:
- `SND_HDA_ALIGNED_MMIO` is a standalone bool used by Tegra/CIX controller code paths.

## `sources/bpf-next/sound/hda/core/Makefile`
Purpose: composes the generic HDA core library objects and optional extensions.

Important symbols/configuration:
- `snd-hda-core-y` includes bus/device/sysfs/regmap/controller/stream/array/hdmi helpers and trace support.
- Optional additions: `component.o` under `CONFIG_SND_HDA_COMPONENT`, `i915.o` under `CONFIG_SND_HDA_I915`.
- Builds auxiliary modules `snd-intel-dspcfg` and `snd-intel-sdw-acpi`.
- `obj-$(CONFIG_SND_HDA_EXT_CORE) += ext/`.

Dependencies:
- Kconfig flags from `core/Kconfig`.

Integration role:
- Defines the reusable controller-independent library consumed by controller frontends.

Risks:
- Trace compilation again depends on custom include flags (`CFLAGS_trace.o := -I$(src)`).

Study notes:
- This file shows the split between generic HDA core, extended core, and Intel-specific side libraries.

## `sources/bpf-next/sound/hda/core/array.c`
Purpose: tiny generic dynamic-array helper used across HDA code.

Important symbols/configuration:
- `snd_array_new()` grows backing storage with `krealloc`, zeroes new space, returns the new element slot, and increments `used`.
- `snd_array_free()` frees backing storage and resets counters.

Dependencies:
- `struct snd_array` from HDA/ALSA headers.

Integration role:
- Underpins mutable collections in sysfs/reconfig code such as init verbs, hints, and pin configs.

Risks:
- Growth hard-stops at `num >= 4096`; callers only get `NULL`.
- Uses pointer arithmetic on `void *` in `memset(nlist + oldsize, ...)`, relying on compiler extensions accepted in kernel builds.

Study notes:
- `alloc_align` determines growth step; arrays are append-only from the helper’s perspective.

## `sources/bpf-next/sound/hda/core/bus.c`
Purpose: initializes the generic HD-audio bus object, command execution defaults, unsolicited event queueing, device list management, and aligned-MMIO helpers.

Important symbols/configuration:
- `snd_hdac_bus_init/exit()`, `snd_hdac_bus_exec_verb[_unlocked]()`.
- Event pipeline: `snd_hdac_bus_queue_event()` and workqueue handler `snd_hdac_bus_process_unsol_events()`.
- Codec registration helpers: `snd_hdac_bus_add_device()` / `snd_hdac_bus_remove_device()`.
- Optional aligned MMIO helpers under `CONFIG_SND_HDA_ALIGNED_MMIO`.

Dependencies:
- `struct hdac_bus`, `struct hdac_device`, `struct hdac_driver`, workqueues, locking, default verb ops from `controller.c`.

Integration role:
- Base object every controller driver builds on; owns stream/codec lists, command mutex, reg lock, and unsolicited event dispatch.

Risks:
- Unsolicited queue uses circular indices without explicit overflow handling; overwrites are possible if producers outrun work processing.
- `snd_hdac_bus_process_unsol_events()` drops the spinlock before invoking driver callbacks, which is correct for sleeping but means device state can change mid-drain.

Study notes:
- `bus->sdo_limit = 8` is a spec-derived default later overridden by Tegra.

## `sources/bpf-next/sound/hda/core/component.c`
Purpose: glue between HDA core and DRM audio components for HDMI/DP power, ELD, and audio-rate synchronization.

Important symbols/configuration:
- Display-power helpers: `snd_hdac_set_codec_wakeup()`, `snd_hdac_display_power()`.
- DRM interaction APIs: `snd_hdac_sync_audio_rate()`, `snd_hdac_acomp_get_eld()`.
- Component lifecycle: `snd_hdac_acomp_init()`, `snd_hdac_acomp_exit()`, `snd_hdac_acomp_register_notifier()`.

Dependencies:
- Linux component framework and `struct drm_audio_component`.
- HDA bus mutex `bus->lock` for serialized power-state tracking.

Integration role:
- Lets controller/codec drivers request display power and communicate audio link state to graphics drivers without directly depending on DRM internals.

Risks:
- `display_power_status` is a bitmask/refset, not a refcount; multiple identical enables on one index do not stack.
- Binding correctness depends on both component ops and optional `audio_ops` being filled by the DRM side.

Study notes:
- `snd_hdac_display_power()` deliberately toggles codec wake override after `get_power()` to refresh link state.

## `sources/bpf-next/sound/hda/core/controller.c`
Purpose: low-level controller mechanics for CORB/RIRB command I/O, PIO fallback, capability parsing, link reset, interrupt control, and DMA buffer allocation.

Important symbols/configuration:
- Command path: `snd_hdac_bus_init_cmd_io()`, `snd_hdac_bus_stop_cmd_io()`, `snd_hdac_bus_send_cmd()`, `snd_hdac_bus_get_response()`, `snd_hdac_bus_update_rirb()`.
- Reset/init path: `snd_hdac_bus_reset_link()`, `snd_hdac_bus_init_chip()`, `snd_hdac_bus_stop_chip()`.
- DMA setup: `snd_hdac_bus_alloc_stream_pages()`, `snd_hdac_bus_free_stream_pages()`.
- Capability parser: `snd_hdac_bus_parse_capabilities()`.

Dependencies:
- Register macros from `sound/hda_register.h`, DMA APIs, `hdac_stream` list owned by the bus.

Integration role:
- Provides the controller-agnostic hardware primitives used by all `azx`-based frontends.

Risks:
- Command response waiting is timing-sensitive; polling mode and “damn long delay” flags exist because some hardware misses normal expectations.
- `snd_hdac_bus_parse_capabilities()` logs unknown capability using `cur_cap` rather than decoded ID, so diagnostics are coarse.
- Several paths treat `0xffff` register reads as controller-in-D3 failure indicators.

Study notes:
- Understanding CORB/RIRB setup and `rirb.cmds[addr]` accounting is key to following all higher-level verb I/O.

## `sources/bpf-next/sound/hda/core/device.c`
Purpose: codec-device core: device creation/registration, node discovery, verb helpers, PCM capability parsing, power helpers, and vendor/chip naming.

Important symbols/configuration:
- Lifecycle: `snd_hdac_device_init/exit/register/unregister()`.
- Command helpers: `snd_hdac_read()`, `_snd_hdac_read_parm()`, `snd_hdac_override_parm()`, `snd_hdac_codec_read/write()`.
- Topology queries: `snd_hdac_get_sub_nodes()`, `snd_hdac_refresh_widgets()`, `snd_hdac_get_connections()`.
- Format helpers: `snd_hdac_stream_format_bits()`, `snd_hdac_stream_format()`, `snd_hdac_spdif_stream_format()`, `snd_hdac_query_supported_pcm()`, `snd_hdac_is_supported_format()`.
- PM helpers under `CONFIG_PM`.

Dependencies:
- HDA bus type, regmap helpers, widget sysfs hooks, runtime PM, PCM core types.

Integration role:
- Turns a raw codec address on a bus into a Linux device with discovered function groups, widget cache/sysfs, naming, and verb accessors.

Risks:
- `snd_hdac_device_unregister()` removes from the bus list, and `snd_hdac_device_exit()` also removes; callers must respect intended lifecycle split to avoid depending on the internal list-empty guard.
- Many reads collapse errors to `-1` or `0`, so bad hardware and unsupported capability cases often converge.
- Connection-list parsing tolerates malformed range/null values but can silently degrade.

Study notes:
- `setup_fg_nodes()` and `snd_hdac_refresh_widgets()` are the key early topology steps after vendor/subsystem/revision reads.
- Vendor names come from a small static table with fallback `Generic %04x`.

## `sources/bpf-next/sound/hda/core/ext/Makefile`
Purpose: builds the extended HDA core library.

Important symbols/configuration:
- `snd-hda-ext-core-y := bus.o controller.o stream.o`.
- Built only when `CONFIG_SND_HDA_EXT_CORE` is enabled.

Dependencies:
- Relies on base `snd-hda-core` objects selected by Kconfig.

Integration role:
- Packages multilink/processing-pipeline/decoupled-stream support separately from the base core.

Risks:
- None in file logic; it is pure build wiring.

Study notes:
- Extended core is intentionally small and layered on top of base core primitives.

## `sources/bpf-next/sound/hda/core/ext/bus.c`
Purpose: extended-core bus support for ASoC-style HDA devices and drivers.

Important symbols/configuration:
- `snd_hdac_ext_bus_init/exit()`.
- `snd_hdac_ext_bus_device_remove()` removes all codec devices created on the bus.
- Driver registration wrappers: `snd_hda_ext_driver_register()` / `snd_hda_ext_driver_unregister()`.

Dependencies:
- Base HDA bus type and `struct hdac_driver`.
- Uses `HDA_DEV_ASOC` as the driver/device type.

Integration role:
- Adds ext-bus metadata (`ext_ops`, `idx`, `cmd_dma_state`) and a bus-side API for registering extended codec drivers.

Risks:
- `snd_hdac_ext_bus_device_remove()` unregisters and then drops device refs for every codec still on the list; callers must ensure no parallel user holds assumptions about bus membership.
- `bus->idx` is hardcoded to `0`, with a FIXME noting no multi-bus assignment scheme.

Study notes:
- This is the extended-bus entry layer; actual link and stream mechanics live in the other `ext/` files.

## `sources/bpf-next/sound/hda/core/ext/controller.c`
Purpose: extended controller support for processing pipelines and HDA multilink operations.

Important symbols/configuration:
- Processing-pipe helpers: `snd_hdac_ext_bus_ppcap_enable()`, `snd_hdac_ext_bus_ppcap_int_enable()`.
- Multilink discovery and lifecycle: `snd_hdac_ext_bus_get_ml_capabilities()`, `snd_hdac_ext_link_free_all()`.
- Link lookup helpers by ID/address/name.
- Link power/refcount APIs: `snd_hdac_ext_bus_link_get()/put()`, plus per-link/all-link power up/down and stream-id map helpers.

Dependencies:
- Parsed `bus->mlcap`/`bus->ppcap` capability pointers from base controller capability scanning.
- Uses bus mutex for link refcount/power sequencing.

Integration role:
- Manages external HDA links as first-class objects, including powering links on demand and stopping command DMA when no links remain active.

Risks:
- `snd_hdac_ext_bus_get_ml_capabilities()` initializes `ref_count = 1` for discovered links, so callers need to understand that “1” means link initially on rather than unreferenced.
- Name-based lookup depends on exact codec-name format `ehdaudio%dD%d`.
- Power state polling uses fixed microsecond loops and returns `-EIO` on timeout with no deeper recovery.

Study notes:
- Extended link power is coupled to command DMA state: last link down stops CORB/RIRB DMA.

## `sources/bpf-next/sound/hda/core/ext/stream.c`
Purpose: extended-core stream management for decoupled host/link DMA and processing-pipeline stream control.

Important symbols/configuration:
- Host-setup entrypoint: `snd_hdac_ext_host_stream_setup()`.
- Apollo Lake special host setup: `snd_hdac_apl_host_stream_setup()`.
- Stream object lifecycle: `snd_hdac_ext_stream_init_all()`, `snd_hdac_ext_stream_free_all()`.
- Decoupling/control: `snd_hdac_ext_stream_decouple[_locked]()`, `snd_hdac_ext_stream_start/clear/reset/setup()`.
- Assignment APIs: `snd_hdac_ext_stream_assign/release()` and `snd_hdac_ext_cstream_assign()`.

Dependencies:
- Base `hdac_stream` APIs, PCI ID check for Apollo Lake, processing-pipeline capability presence (`bus->ppcap`).

Integration role:
- Extends normal stream assignment so a stream can be used as coupled, host-only, or link-only, with explicit decoupling state reflected into PP registers.

Risks:
- Stream assignment scans lists for first free/open slot; no fairness or topology awareness.
- Reset/setup helpers assume PP registers are accessible and properly initialized.
- Decoupling correctness depends on lock discipline; mixed host/link ownership is tracked by `opened` vs `link_locked`.

Study notes:
- The host/link split is the core concept here; read `snd_hdac_ext_stream_assign()` and `snd_hdac_ext_stream_release()` together.

## `sources/bpf-next/sound/hda/core/hda_bus_type.c`
Purpose: registers the Linux `hdaudio` bus type and provides codec-driver matching/modalias generation.

Important symbols/configuration:
- Matching helpers: `hdac_get_device_id()`, `hda_bus_match()`.
- Uevent helper: `hda_uevent()` emits `MODALIAS=hdaudio:v...`.
- Global bus object: `snd_hda_bus_type`.

Dependencies:
- `struct hda_device_id`, `struct hdac_device`, `struct hdac_driver`.

Integration role:
- Enables codec devices created by `device.c` to bind against HDA codec drivers and request modules via modalias.

Risks:
- Match logic is strict on `vendor_id` and optional `rev_id`; anything requiring looser matching must provide a custom `hdrv->match`.
- There is a dead `return 1;` after the explicit if/else in `hda_bus_match()`, indicating harmless unreachable code.

Study notes:
- This is the registration anchor for the whole codec-driver side of the HDA subsystem.
