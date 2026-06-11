## `sources/bpf-next/sound/soc/intel/catpt/core.h`
Central CATPT driver contract: defines `catpt_dev`, `catpt_spec`, IPC state (`catpt_ipc`, `catpt_ipc_msg`), module metadata, and stream runtime objects shared across probe, DSP, loader, IPC, PCM, and sysfs code. Dependencies are local ABI headers `messages.h`/`registers.h` plus Linux DMA/ALSA types; study `catpt_spec`, `catpt_module_type`, `catpt_stream_runtime`, and `CATPT_IPC_RET()` first because they explain silicon-specific layout, power/firmware state, and how positive DSP replies are normalized into Linux errors.

## `sources/bpf-next/sound/soc/intel/catpt/device.c`
Platform-driver entrypoint for CATPT: ACPI probe/remove, system/runtime PM, IRQ registration, coherent Dx context allocation, board-device spawning, and LPT/WPT per-platform descriptors. It integrates the whole stack by sequencing `catpt_dsp_power_up()`, `catpt_dmac_probe()`, firmware boot, component registration, and `pm_runtime`; key risks are the intentionally non-failing system suspend path (`catpt_suspend()` always returns 0), hardcoded BAR offsets/firmware names in `lpt_desc`/`wpt_desc`, and tight dependence on child-driver/module lifetime checks via `try_module_get()`.

## `sources/bpf-next/sound/soc/intel/catpt/dsp.c`
Low-level DSP control and DMA engine plumbing: requests/configures DW DMA memcpy channels, toggles HMDC demand mode, manages SRAM power-gating, reset/stall/clock selection, performs power up/down register choreography, and packages devcoredumps. Important dependencies are `dw_dma_*`, MMIO helpers from `registers.h`, and `catpt_spec` masks/bits; study `catpt_dsp_select_lpclock()`, `catpt_dsp_set_srampge()`, and `catpt_coredump()` because they encode the silicon bring-up/power model, with risks around fixed poll/udelay timings and the firmware-hash extraction from the fifth space-separated `fw_info` segment.

## `sources/bpf-next/sound/soc/intel/catpt/ipc.c`
Implements CATPT host<->DSP message transport, including mailbox setup after firmware-ready, serialized request sending, immediate vs delayed reply completion handling, notification parsing, and split hardirq/threaded-IRQ paths. Core symbols are `catpt_ipc_arm()`, `catpt_dsp_do_send_msg()`, `catpt_dsp_process_response()`, `catpt_dsp_irq_handler()`, and `catpt_dsp_irq_thread()`; risks are limited recovery (`TODO` after timeout/coredump), strict outbox-size assumptions for request/reply buffers, and mixed locking (`mutex` for API serialization, `spinlock` for in-flight mailbox state).

## `sources/bpf-next/sound/soc/intel/catpt/loader.c`
Firmware/resource loader and D3 context save/restore path: defines packed firmware headers, SRAM resource helpers, DMA-based dumping/restoration of stream/module/memdump state, base firmware loading, and first-boot postprocessing. It integrates with PM resume/suspend and module templates via `catpt_boot_firmware()`/`catpt_first_boot_firmware()`; study `catpt_load_block()`, `catpt_restore_basefw()`, and `catpt_arm_stream_templates()` usage, and note two visible risks: firmware parsing validates signatures/module IDs but not full file bounds, and `catpt_request_region()` assumes `root->child` exists before dereferencing.

## `sources/bpf-next/sound/soc/intel/catpt/messages.c`
Thin marshalling layer for firmware IPC ABI: wraps global and stream commands such as version query, stream allocation/free, device-format programming, Dx entry, mixer info, reset/pause/resume, volume, write position, and loopback mute. The most interesting piece is `catpt_ipc_alloc_stream()`, which manually reshapes a struct around a flex-array payload using `offsetof()`/`memmove()`; risks are ABI fragility from packed structs/bitfields and the fact that payload sizing is fully caller-driven.

## `sources/bpf-next/sound/soc/intel/catpt/messages.h`
Protocol header for the CATPT firmware ABI: reply codes, global/stream/notify message bitfields, audio/ring/module/memory structures, Dx save metadata, and firmware-ready/notification payload layouts. This file is the canonical dependency for IPC marshalling and response decoding; study `union catpt_global_msg`, `union catpt_stream_msg`, `union catpt_notify_msg`, module IDs, and `catpt_dx_context`, with the main risk being packed bitfield layout tight-coupling to the expected compiler/endianness contract.

## `sources/bpf-next/sound/soc/intel/catpt/pcm.c`
ALSA SoC frontend/backend implementation for CATPT streams: static topology templates, stream lifetime (`startup`/`hw_params`/`prepare`/`trigger`), page-table packing, volume/mute controls, DAPM widgets/routes, and component registration. Integration points are IPC allocation/controls, `pm_runtime` for SSP format programming, and loader-populated module metadata; study `catpt_arrange_page_table()`, `catpt_dai_hw_params()`, `catpt_stream_update_position()`, and `catpt_arm_stream_templates()`, while watching risks like runtime mutation of global template objects, hardcoded half-buffer offload behavior, and stubbed WAVES controls that currently do nothing.

## `sources/bpf-next/sound/soc/intel/catpt/registers.h`
Register map and MMIO helper layer for CATPT SHIM, PCI, DMA, SSP, and DRAM address translation. It defines all clock/power/IPC bit masks, default reset values, host<->DSP DRAM offset conversions, SRAM sizing macros, and `readl`/`writel`/poll wrappers that every low-level file uses; study the `catpt_*_addr()` and `catpt_*_poll_*()` macros first, and note the usual macro risks: multiple evaluations are mostly avoided but side effects remain possible if callers are careless.

## `sources/bpf-next/sound/soc/intel/catpt/sysfs.c`
Small sysfs surface exposing `fw_version` and cached `fw_info` via `catpt_attr_groups`. It depends on runtime PM and IPC version querying; risk is low, but `fw_info_show()` assumes firmware-ready state was previously established and serves the cached string without additional synchronization or validity checks.

## `sources/bpf-next/sound/soc/intel/catpt/trace.h`
Tracepoint definitions for IRQ/IPCC/IPCD headers and optional payload hex dumps. It integrates through `CREATE_TRACE_POINTS` in `device.c` and runtime calls from IPC code; study `TRACE_EVENT_CONDITION(catpt_ipc_payload)` if tracing behavior matters, and note the operational risk that payload tracing can expose raw firmware/mailbox contents.

## `sources/bpf-next/sound/soc/intel/common/Makefile`
Build wiring for the shared Intel ASoC ACPI match library and optional SDCA quirks object. Its role is purely integration: the `snd-soc-acpi-intel-match-y` aggregate controls which per-platform machine-table sources are linked, so omissions here silently remove platform coverage.

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-adl-match.c`
Alder Lake machine-selection tables for both I2S and SoundWire: large collections of codec ID sets, endpoint descriptors, ADR device arrays, link compositions, and exported `snd_soc_acpi_intel_adl_machines[]` / `_sdw_machines[]`. Dependencies are `sound/soc-acpi*` and `ssp-common`; study the exported machine arrays and how repeated codec IDs rely on `machine_quirk`/`tplg_quirk_mask`, with risk concentrated in table ordering and correctness of aggregated endpoint/group metadata.

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-arl-match.c`
Arrow Lake ACPI match file with a smaller I2S table and a richer SoundWire table, plus `sof_sdw_get_tplg_files` hooks for function-topology expansion. Its core role is describing valid link/codec topologies for `sof_sdw`; risks are the same as other SDW match files but sharper here because multiple CS42L43/CS35L56 variants share similar link masks and depend on precise endpoint grouping.

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-bxt-match.c`
Broxton/Apollolake I2S machine tables plus a DMI-based `apl_quirk()` that can suppress one match on specific RVP boards. Important symbols are `apl_table`, `apl_quirk()`, and `snd_soc_acpi_intel_bxt_machines[]`; study the quirk path because it alters otherwise static ACPI matching through board identity.

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-byt-match.c`
Baytrail machine-selection tables with DMI callbacks that redirect generic matches to `byt_rt5672` or `byt_pov_p1006w`. The integration role is legacy SST/SoF machine-driver choice from codec IDs plus board quirks; risk centers on global mutable `byt_machine_id` and the dependence on DMI matching side effects before returning the final machine entry.

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-cfl-match.c`
Coffee Lake placeholder tables: both exported machine arrays are empty. Study value is mainly negative evidence, showing this selector layer intentionally contributes no platform-specific matches here.

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-cht-match.c`
Cherry Trail/Braswell selector tables with several special cases: Surface 3 remap, bogus ESSX8316 suppression, and Lenovo Yoga Tab 3 Pro codec-missing workaround. Important symbols are the DMI tables and `cht_quirk()`, `cht_ess8316_quirk()`, `lenovo_yt3_x90_quirk()`; risk is that broad wildcard ACPI IDs depend on these callbacks to skip or redirect entries correctly.

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-cml-match.c`
Comet Lake I2S and SoundWire match tables, including multiple identical `10EC5682` entries distinguished only by codec-list quirk data and a comment explicitly stating ordering matters. Study `snd_soc_acpi_intel_cml_machines[]` and `_sdw_machines[]`; the main risk is first-match behavior combined with BIOSes that over-enable links, handled here through intentionally overlapping link masks.

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-cnl-match.c`
Cannon Lake tables: a small I2S list plus SDW entries for an `rt5682` platform and mockup topologies. Dependencies include the mockup-match header; risk is low but worth noting that test/mockup link sets are exported alongside real platform descriptors.

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-ehl-match.c`
Elkhart Lake selector with a single real machine entry (`10EC5660` -> `ehl_rt5660`). This is straightforward table data; the only study note is that there are no quirks or SDW alternatives visible here.

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-glk-match.c`
Gemini Lake I2S match table for ALC298, DA7219, RT5682, CS42L42, and ESSX8336-based systems, with codec-list quirks used to differentiate external amp population. The integration role is pure machine-driver/topology selection; risk comes from repeated IDs whose interpretation depends on `quirk_data` contents and table order.

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-hda-match.c`
Generic HDA+ACPI fallback selector exporting a single machine with runtime topology suffix logic via `tplg_quirk_mask`. It is intentionally broad and minimal; the main study note is that this file exists as a catch-all rather than a codec-specific enumerator.

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-hsw-bdw-match.c`
Haswell/Broadwell machine table with four static ACPI-ID-to-driver mappings, including the same codecs referenced by the CATPT-specific driver. There are no quirks or SDW paths here, so risk is simply missed coverage if SSDT IDs diverge.

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-icl-match.c`
Ice Lake selector with one small I2S table and SDW topologies for headset + amp arrangements, including mono-amp fallback. Study the exported `_sdw_machines[]` because overlapping link masks encode policy; risk is the usual first-match sensitivity across similar topologies.

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-jsl-match.c`
Jasper Lake I2S machine table with repeated codec IDs resolved by speaker-amp quirk data and one RT5650 special case. Integration is entirely selection logic; risk is ambiguity across repeated `DLGS7219` and RT5682 headphone entries if codec lists are incomplete or misleading.

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-kbl-match.c`
Kaby Lake I2S machine table covering several external-amp combinations through duplicated IDs plus `machine_quirk` codec-list filters. Study `snd_soc_acpi_intel_kbl_machines[]`; the main risk is subtle first-match selection errors because many entries reuse the same ACPI ID but imply different topology files or machine drivers.

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-lnl-match.c`
Lunar Lake is SDW-heavy here: empty I2S list, large exported `_sdw_machines[]`, mockup-first ordering, SDCA machine checks, and many aggregated multi-amp endpoint layouts. Key dependencies are `sof-function-topology-lib`, `soc-acpi-intel-sdca-quirks.h`, and mockup tables; risks are high table-order sensitivity and the need to understand `machine_check` callbacks because some entries only apply when RT712-VB peripherals are detected.

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-mtl-match.c`
Meteor Lake match file combines I2S selection with the largest SDW topology matrix in this subset: RT7xx, RT13xx, CS42L43, CS35L56/63, TAS2783, mockups, function-topology callbacks, and SDCA quirks. Study the exported `_sdw_machines[]` plus partial-array `num_adr` usage and feedback endpoint groupings; risks include heavy order dependence, reused tplg filenames across distinct feedback/aggregation layouts, and many assumptions baked into endpoint ordering.

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-nvl-match.c`
NVL currently provides an empty I2S list and only mockup-based SDW machine tables. This is effectively scaffolding/integration wiring; the obvious risk is that no real hardware descriptors exist in the visible code.

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-ptl-match.c`
Panther Lake machine-selection tables with an explicit header warning that SDW table order matters by superset/subset link-mask matching. It mixes I2S, SDCA-gated SDW entries, mockups, CS42L43/CS35L56 multi-amp layouts, and RT71x/RT1320 combinations; study `snd_soc_acpi_intel_ptl_sdw_machines[]` carefully, with risk centered on overlapping masks and a few unusual same-link multi-device compositions.

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-rpl-match.c`
Raptor Lake selector covering I2S boards and many SoundWire permutations for RT711/RT1316/RT1318/RT714 plus CS42L43. Core symbols are the exported `snd_soc_acpi_intel_rpl_machines[]` and `_sdw_machines[]`; risks are repetitive overlapping link masks and identical codec IDs whose resolution depends on table order and codec-list quirks.

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-sdca-quirks.c`
Single helper implementation for SDCA-based machine filtering: `snd_soc_acpi_intel_sdca_is_device_rt712_vb()` scans `sdw_intel_ctx->peripherals` and checks `SDCA_QUIRKS_RT712_VB`. Its integration role is nonstandard but important because some machine-table `machine_check` callbacks pass a SoundWire context instead of a `snd_soc_acpi_mach *`; risk is mostly API misuse by callers expecting the traditional callback argument type.

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-sdca-quirks.h`
Header exposing the RT712-VB quirk predicate to match-table sources. Study note is simply that it formalizes the nonstandard `void *arg` callback contract used by several SDW tables.

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-sdw-mockup-match.c`
Defines synthetic SoundWire ADR/link topologies for mock headset/amp/mic/multi-function devices and exports them for reuse across multiple platform match files. It is test/support scaffolding rather than product enumeration; risks are intentional artificiality and a visible naming typo in `"sdw_mockup_mmulti-function"`.

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-sdw-mockup-match.h`
Extern declarations for the four exported mockup link tables. Its role is straightforward shared linkage for mock configurations; risk is negligible.

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-skl-match.c`
Skylake machine-selection table with three I2S-oriented entries and a simple codec-list quirk for one path. This is one of the smallest selectors in the set; study it mainly as the baseline pattern before the later, more complex multi-entry quirk tables.
