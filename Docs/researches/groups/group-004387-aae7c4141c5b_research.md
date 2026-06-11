## `sources/bpf-next/sound/soc/soc-utils-test.c`
- Purpose: KUnit coverage for ASoC bit-clock helpers, especially `snd_soc_tdm_params_to_bclk()` and `snd_soc_params_to_bclk()`.
- Important symbols: large `tdm_params_to_bclk_cases[]` matrix encodes expected BCLK outcomes across rate/format/channel/TDM variants; `test_tdm_params_to_bclk_one()` and `test_snd_soc_params_to_bclk_one()` synthesize `snd_pcm_hw_params`.
- Dependencies: KUnit, ALSA PCM hw-param helpers, and exported helpers from `soc-utils.c`.
- Integration role: regression oracle for default PCM framing, I2S-like slot rounding via `slot_multiple`, fixed-slot TDM, and aliasing between `slot_multiple == 0` and `1`.
- Risks/study notes: tests assert only valid-format positive paths; no negative-format/error-path coverage, overflow coverage, or direct `snd_soc_calc_*` unit tests.

## `sources/bpf-next/sound/soc/soc-utils.c`
- Purpose: shared ASoC utility layer for error logging, frame/BCLK math, and dummy codec/platform registration.
- Important symbols: `snd_soc_ret()` suppresses logs for expected probe/support errors; `snd_soc_calc_frame_size()`, `snd_soc_params_to_frame_size()`, `snd_soc_calc_bclk()`, `snd_soc_params_to_bclk()`, and `snd_soc_tdm_params_to_bclk()` implement exported framing math.
- Dummy integration: `dummy_platform`, `dummy_codec`, `dummy_dai`, `snd_soc_dummy_dlc`, `snd_soc_dai_is_dummy()`, `snd_soc_component_is_dummy()`, `snd_soc_dlc_is_dummy()`, plus faux-device lifecycle in `snd_soc_util_init/exit()`.
- Dependencies: ALSA core/PCM/SOC APIs, `faux_device`, kernel math `roundup`, module/export infrastructure.
- Risks/study notes: math uses `int`, so very large rates/widths/slots could overflow silently; `snd_soc_calc_frame_size()` multiplies `channels * tdm_slots`, but callers typically pass `tdm_slots` as the effective slot count and `channels=1` for TDM BCLK.

## `sources/bpf-next/sound/soc/sof/Kconfig`
- Purpose: top-level Kconfig for SOF core, transport enumeration, IPC families, developer/debug features, and per-vendor subtrees.
- Important configuration: `SND_SOC_SOF_TOPLEVEL` gates the menu; `SND_SOC_SOF_{PCI,ACPI,OF}` control discovery backends; `SND_SOC_SOF` is hidden and selected by platform drivers; `SND_SOC_SOF_IPC3`/`IPC4` mark supported protocol implementations.
- Debug/developer controls: strict ABI checks, newer-IPC fallback, nocodec modes, probe workqueue forcing, trace/debugfs/IPC flood/injector options, retain-DSP-context, verbose IPC.
- Integration role: drives which objects build in `sof/Makefile`, which helper modules appear as client devices, and whether debug client modules can exist.
- Risks/study notes: many options are intentionally non-user-selectable and rely on `select`; `ALLOW_FALLBACK_TO_NEWER_IPC_VERSION` materially changes firmware/profile resolution behavior in `fw-file-profile.c`.

## `sources/bpf-next/sound/soc/sof/Makefile`
- Purpose: object composition for SOF core, IPC3/IPC4 feature sets, client/debug modules, utilities, and vendor subdirectories.
- Important build logic: `snd-sof-y` defines core objects; IPC-specific objects are appended conditionally; `snd-sof-utils.o` and `snd-sof-nocodec.o` are separate modules.
- Debug/client modules: builds flood-test, message injector, kernel injector, and probes client modules behind config flags; probe helpers are IPC-version-extended.
- Integration role: ties Kconfig selections to loadable kernel modules and subdirectory recursion for Intel/AMD/i.MX/MediaTek/Xtensa.
- Risks/study notes: client/probe functionality depends on both core SOF and client/probe configs; `snd-sof-utils.o` is always built with `CONFIG_SND_SOC_SOF`, separate from `snd-sof.o`.

## `sources/bpf-next/sound/soc/sof/amd/Kconfig`
- Purpose: AMD SOF platform selection, shared ACP common layer, SoundWire support, and AMD-specific probe-client enablement.
- Important configuration: `SND_SOC_SOF_AMD_COMMON` selects SOF core, IPC3, PCI device support, Xtensa support, ACP probes, and ACPI helpers; platform toggles exist for Renoir, Vangogh, Rembrandt, ACP6.3, ACP7.0/7.1.
- SoundWire controls: `SND_SOC_SOF_AMD_SOUNDWIRE_LINK_BASELINE` hidden baseline; `SND_SOC_SOF_AMD_SOUNDWIRE` user-visible support depends on ACPI and `SOUNDWIRE_AMD`.
- Integration role: determines which AMD modules in `amd/Makefile` build and whether probe client registration hooks are enabled.
- Risks/study notes: most symbols are selected indirectly; SoundWire capability is split between generic link baseline and full SOF SoundWire enablement.

## `sources/bpf-next/sound/soc/sof/amd/Makefile`
- Purpose: build recipe for AMD ACP common code and per-generation PCI/platform wrappers.
- Important build groups: `snd-sof-amd-acp-y` is the shared runtime stack; optional `acp-probes.o` is added with `CONFIG_SND_SOC_SOF_ACP_PROBES`.
- Per-platform modules: Renoir, Rembrandt, Vangogh, ACP6.3, ACP7.0 each package a PCI shim plus a platform-specific DAI/ops file.
- Integration role: shared module exports the common symbol namespace consumed by generation-specific wrappers.
- Risks/study notes: per-generation modules are thin veneers; most functional behavior lives in the shared `snd-sof-amd-acp.o`.

## `sources/bpf-next/sound/soc/sof/amd/acp-common.c`
- Purpose: AMD-common SOF helpers for panic/oops dumping, machine-driver selection, SoundWire-based alternative machine matching, and the shared `snd_sof_dsp_ops`.
- Important symbols: `amd_sof_ipc_dump()`, `amd_sof_dump()`, `amd_sof_machine_select()`, and exported `sof_acp_common_ops`.
- Dependencies: ACP mailbox/register helpers, SOF core panic printers, Xtensa arch ops, ACPI machine tables, optional SoundWire AMD helpers.
- Integration role: central dispatch table wiring probe/remove, firmware load/run, IPC, PCM callbacks, PM, tracing, machine registration, debugfs regions, and probe-client registration.
- Risks/study notes: SoundWire machine selection mutates `mach->mach_params` in place; panic dump path depends on correct `debug_box`/`dsp_box` offsets being established before/after `FW_READY`.

## `sources/bpf-next/sound/soc/sof/amd/acp-dsp-offset.h`
- Purpose: register/offset constant map for ACP DMA, DSP, ATU, interrupt, SHA, scratch, cache, and SoundWire wake/error blocks across ACP generations.
- Important content: separate ACP vs ACP70 DMA layouts, PGFSM/clkmux bases, interrupt status/control offsets, scratch base, cache registers, SoundWire wake/PME bits.
- Integration role: low-level ABI between C code and ACP MMIO layout; widely consumed by loader, IPC, stream, PM, IRQ, and PCI descriptor files.
- Risks/study notes: many macros alias newer generations to older offsets; correctness is entirely register-map dependent, with no type safety.

## `sources/bpf-next/sound/soc/sof/amd/acp-ipc.c`
- Purpose: AMD ACP mailbox transport and IRQ-thread-side IPC processing.
- Important symbols: `acp_mailbox_{read,write}()`, `acp_sof_ipc_send_msg()`, `acp_sof_ipc_irq_thread()`, `acp_sof_ipc_msg_data()`, `acp_set_stream_data_offset()`.
- Dependencies: scratch-memory memcpy helpers from `acp.c`, SOF IPC core callbacks, ACP semaphore/doorbell registers, compress probe support.
- Integration role: serializes host->DSP message send through hardware semaphore; handles DSP->host request/reply, panic detection, FW-first-boot special case, and probe-compress position interrupts.
- Risks/study notes: reply handling explicitly ignores unmatched replies; `acp_sof_ipc_get_window_offset()` is stubbed to `0`; semaphore acquisition is busy-polled and returns `-EINVAL` on timeout.

## `sources/bpf-next/sound/soc/sof/amd/acp-loader.c`
- Purpose: firmware block staging and pre-run DMA/SHA transfer orchestration for ACP DSP firmware.
- Important symbols: `acp_dsp_block_{read,write}()`, `acp_dsp_pre_fw_run()`, `acp_sof_dsp_run()`, `acp_sof_load_signed_firmware()`, `configure_pte_for_fw_loading()`.
- Dependencies: PCI DMA-coherent allocation, SHA/DMA runners from `acp.c`, per-chip descriptor data, SOF firmware loader interfaces.
- Integration role: accumulates IRAM/DRAM/SRAM image fragments, builds scratch PTEs, launches SHA DMA to IRAM and plain DMA to DRAM/SRAM, optionally enables cache window, then frees staging buffers.
- Risks/study notes: buffer lifetime is manual and split across block-write and pre-run; size bookkeeping is incremental (`size + offset`), so malformed firmware sections could skew final lengths; signed-image path only loads code+data bins here.

## `sources/bpf-next/sound/soc/sof/amd/acp-pcm.c`
- Purpose: AMD-specific PCM open/close/hw_params/pointer callbacks.
- Important symbols: `acp_pcm_open()`, `acp_pcm_close()`, `acp_pcm_hw_params()`, `acp_pcm_pointer()`.
- Dependencies: per-stream allocator/configurator from `acp-stream.c`, SOF PCM lookup helpers, IPC position reads.
- Integration role: binds an `acp_dsp_stream` to ALSA runtime, programs stream PTEs, exposes physical register window via `platform_params`, and publishes buffer size into scratch memory for firmware use.
- Risks/study notes: `acp_pcm_pointer()` returns 0 on lookup/read errors; `params` argument is unused beyond the signature.

## `sources/bpf-next/sound/soc/sof/amd/acp-probes.c`
- Purpose: AMD implementation of SOF probe client host ops using compressed-stream plumbing.
- Important symbols: `acp_probes_ops`, `acp_probes_register()`, `acp_probes_unregister()`, and compr callbacks for startup/shutdown/set_params/trigger/pointer.
- Dependencies: SOF client framework, compress runtime, shared ACP stream allocator/configurator.
- Integration role: creates `"acp-probes"` client device, reserves an ACP stream for probe capture, writes probe buffer size to scratch, and reports accumulated compressed position.
- Risks/study notes: trigger callback is intentionally no-op; shutdown assumes `runtime->private_data` still points to a valid ACP stream.

## `sources/bpf-next/sound/soc/sof/amd/acp-stream.c`
- Purpose: ACP stream-slot allocator and stream PTE programming for DMA buffers.
- Important symbols: `acp_dsp_stream_config()`, `acp_dsp_stream_{get,put,init}()`, plus `PTE_GRP{1..8}_OFFSET`.
- Dependencies: SG-buffer address extraction, scratch-memory layout in `struct scratch_reg_conf`, ATU MMIO registers, chip descriptor `sram_pte_offset`.
- Integration role: maps one of eight stream tags to ATU group registers and scratch PTE arrays, stores per-stream `reg_offset` for firmware, and marks stream ownership in `acp_dev_data.stream_buf`.
- Risks/study notes: allocator is simple linear scan with `active` bit only; no locking is visible here, so concurrency safety depends on higher layers.

## `sources/bpf-next/sound/soc/sof/amd/acp-trace.c`
- Purpose: AMD host trace logger setup/teardown using reserved ACP stream tag `8`.
- Important symbols: `acp_sof_trace_init()` and `acp_sof_trace_release()`.
- Dependencies: shared ACP stream allocator/configurator, SOF trace IPC params.
- Integration role: binds the debug trace DMA buffer to an ACP stream and returns `stream_tag` plus physical register window to firmware.
- Risks/study notes: hard-coded `NUM_PAGES = 16` and fixed logger stream tag assume firmware/hardware conventions.

## `sources/bpf-next/sound/soc/sof/amd/acp.c`
- Purpose: core AMD ACP hardware control: init/reset/power, DMA descriptors, SHA/PSP flow, IRQ routing, SoundWire wake handling, suspend/resume, probe/remove.
- Important symbols: module param `enable_fw_debug`; quirk table `acp_sof_quirk_table`; DMA/SHA helpers; `amd_sof_acp_{probe,remove,suspend,resume}`; `acp_irq_handler/thread`.
- Dependencies: PCI, DMI quirks, SoundWire AMD APIs, SOF core hooks, ACP register constants, scratch/DMA descriptor structs.
- Integration role: establishes MMIO mapping, IRQs, mailbox region layout, dmic platform device, optional SoundWire context, firmware quirk filenames, and runtime PM behavior for all AMD SOF generations.
- Risks/study notes: reset path diverges for SoundWire clock-stop mode; several flows depend on `pci_rev`; probe cleanup is manual with multiple `goto` exits; scratch memcpy assumes 32-bit granularity.

## `sources/bpf-next/sound/soc/sof/amd/acp.h`
- Purpose: AMD ACP private ABI header for constants, register semantics, scratch/DMA layout structs, device state, and function prototypes.
- Important content: generation IDs, timeouts, reset/power bits, DMA/SHA constants, `scratch_ipc_conf`, `scratch_reg_conf`, `acp_dsp_stream`, `sof_amd_acp_desc`, `acp_dev_data`.
- Integration role: shared contract across all AMD source files and PCI wrappers; `sof_amd_acp_desc` is the key per-chip descriptor injected via `sof_dev_desc->chip_info`.
- Risks/study notes: layout structs encode DSP/host shared memory ABI; changing field order would break firmware communication.

## `sources/bpf-next/sound/soc/sof/amd/acp63.c`
- Purpose: ACP6.3/Phoenix platform-specific DAI exposure and ops initialization.
- Important symbols: `acp63_sof_dai[]` and `sof_acp63_ops_init()`.
- Dependencies: shared `sof_acp_common_ops`, ALSA DAI driver structures.
- Integration role: clones common AMD ops and substitutes a five-DAI table covering HS/BT/SP/DMIC/HS-virtual interfaces with rate/channel/format limits.
- Risks/study notes: functionality is declarative only; behavior still comes from common callbacks.

## `sources/bpf-next/sound/soc/sof/amd/acp70.c`
- Purpose: ACP7.0/7.1 platform-specific DAI exposure and ops initialization.
- Important symbols: `acp70_sof_dai[]` and `sof_acp70_ops_init()`.
- Dependencies: shared AMD common ops.
- Integration role: same pattern as ACP6.3, providing generation-specific DAI registration for PCI ACP70/71/72 devices.
- Risks/study notes: DAI table is nearly identical to ACP6.3, so actual generation differences are mostly in chip descriptors and core ACP logic.

## `sources/bpf-next/sound/soc/sof/amd/pci-acp63.c`
- Purpose: PCI probe wrapper and static SOF descriptor for ACP6.3 devices.
- Important symbols: `acp63_chip_info`, `acp63_desc`, `acp63_pci_probe()`, PCI ID table/driver.
- Dependencies: shared AMD ops/module namespace, `sof_pci_probe/remove`, AMD machine config tables.
- Integration role: validates `pci->revision == ACP63_PCI_ID`, checks `snd_amd_acp_find_config()` flags, and hands control to generic SOF PCI probe with ACP6.3 descriptor.
- Risks/study notes: descriptor pins IPC3 only and default firmware/topology paths under `amd/sof` and `amd/sof-tplg`.

## `sources/bpf-next/sound/soc/sof/amd/pci-acp70.c`
- Purpose: PCI wrapper and descriptor for ACP7.0/7.1/7.2 devices.
- Important symbols: `acp70_chip_info`, `acp70_desc`, `acp70_pci_probe()`.
- Dependencies: generic SOF PCI layer and AMD machine tables.
- Integration role: accepts three PCI revisions, selects ACP70 ops, and exposes SoundWire-related chip metadata (`ext_intr_stat1`, wake/error offsets, link count).
- Risks/study notes: same PCI device ID is shared; revision gate is the real platform selector.

## `sources/bpf-next/sound/soc/sof/amd/pci-rmb.c`
- Purpose: PCI wrapper and SOF descriptor for Rembrandt ACP.
- Important symbols: `rembrandt_chip_info`, `rembrandt_desc`, `acp_pci_rmb_probe()`.
- Dependencies: generic SOF PCI layer, AMD machine config tables.
- Integration role: revision-gates to `ACP_RMB_PCI_ID`, checks board config flag, then uses `sof_rembrandt_ops`.
- Risks/study notes: chip descriptor is leaner than ACP63/70 and does not include SoundWire-specific fields here.

## `sources/bpf-next/sound/soc/sof/amd/pci-rn.c`
- Purpose: PCI wrapper and SOF descriptor for Renoir ACP.
- Important symbols: `renoir_chip_info`, `renoir_desc`, `acp_pci_rn_probe()`.
- Dependencies: SOF PCI device helper and AMD machine configuration detection.
- Integration role: enables `use_acpi_target_states`, Renoir-specific clkmux/probe offsets, and IPC3 firmware/topology defaults.
- Risks/study notes: remove callback uses `return sof_pci_remove(pci);` in a `void` function style; semantically fine in C but worth noticing when reading.

## `sources/bpf-next/sound/soc/sof/amd/pci-vangogh.c`
- Purpose: PCI wrapper and descriptor for Vangogh ACP.
- Important symbols: `vangogh_chip_info` with `.name = "vangogh"`, `vangogh_desc`, `acp_pci_vgh_probe()`.
- Dependencies: SOF PCI layer and AMD Vangogh machine tables.
- Integration role: selects `sof_vangogh_ops`, which can override firmware loading and post-boot delay via DMI quirks.
- Risks/study notes: chip descriptor is minimal; quirk-sensitive behavior is deferred to `vangogh.c` and common probe code.

## `sources/bpf-next/sound/soc/sof/amd/rembrandt.c`
- Purpose: Rembrandt-specific DAI table and ops initializer.
- Important symbols: `rembrandt_sof_dai[]`, `sof_rembrandt_ops_init()`.
- Dependencies: shared AMD common ops.
- Integration role: exposes HS/BT/SP/DMIC/HS-virtual DAIs and binds them into a copy of `sof_acp_common_ops`.
- Risks/study notes: no Rembrandt-only control flow here; this file is mostly capability declaration.

## `sources/bpf-next/sound/soc/sof/amd/renoir.c`
- Purpose: Renoir-specific DAI table and ops initializer.
- Important symbols: `renoir_sof_dai[]`, `sof_renoir_ops_init()`.
- Dependencies: shared AMD common ops.
- Integration role: defines a smaller four-DAI layout (BT/SP/DMIC/SP-virtual) than later generations.
- Risks/study notes: channel/rate caps are policy here; all transport/runtime behavior remains shared.

## `sources/bpf-next/sound/soc/sof/amd/vangogh.c`
- Purpose: Vangogh-specific DAI table plus quirk-driven ops overrides.
- Important symbols: `vangogh_sof_dai[]`, `sof_vangogh_post_fw_run_delay()`, `sof_vangogh_ops_init()`.
- Dependencies: DMI quirk table from `acp.c`, shared AMD common ops, optional signed-firmware loader.
- Integration role: clones common ops, installs Vangogh DAIs, and conditionally swaps in `acp_sof_load_signed_firmware` and a post-firmware-run delay hook.
- Risks/study notes: post-boot delay only applies after first boot; comments describe suspend/resume instability mitigation rather than a generic requirement.

## `sources/bpf-next/sound/soc/sof/compress.c`
- Purpose: SOF compressed-stream ALSA ops and bookkeeping.
- Important symbols: `sof_compressed_ops`, `snd_sof_compr_fragment_elapsed()`, `sof_compr_{open,free,set_params,trigger,copy,pointer}`.
- Dependencies: SOF IPC messaging, firmware ABI version check, page-table creation, ALSA compress runtime/workqueue helpers.
- Integration role: allocates DMA pages, sends `SOF_IPC_STREAM_PCM_PARAMS`, tracks copied bytes using reported host position, and schedules fragment-elapsed callbacks outside IRQ context.
- Risks/study notes: requires FW ABI `>= 3.22.0`; frame format is hard-coded to `S32_LE`; copy paths clamp `count` to ring size and rely on wraparound arithmetic.

## `sources/bpf-next/sound/soc/sof/control.c`
- Purpose: generic control dispatch layer from ALSA mixer/enum/bytes kcontrols into IPC-topology-specific control ops.
- Important symbols: `snd_sof_{volume,switch,enum,bytes}_get/put`, `snd_sof_bytes_ext_{put,get,volatile_get}`, `snd_sof_volume_info()`.
- Dependencies: `snd_sof_control` private data embedded in topology objects, `sof_ipc_get_ops(sdev, tplg)`, runtime PM for volatile reads.
- Integration role: thin adapter so IPC3/IPC4 topology implementations can provide per-control behavior without changing ALSA-facing function signatures.
- Risks/study notes: default fallback often returns `0`/`false` silently when no backend callback exists; `bytes_ext_volatile_get` is the only path here that explicitly runtime-resumes and boots DSP first.

## `sources/bpf-next/sound/soc/sof/core.c`
- Purpose: SOF device lifecycle, environment selection, firmware boot state machine, machine-driver binding, and platform/component registration.
- Important symbols: module params for firmware/topology/IPC overrides and debug/timeouts; `sof_set_fw_state()`, `snd_sof_device_probe/remove/shutdown()`, `sof_machine_check()`, `sof_select_ipc_and_paths()`, `sof_probe_continue()`.
- Dependencies: platform ops tables, machine-selection helpers, firmware/profile resolver, IPC/debug/trace subsystems, runtime PM, client registration.
- Integration role: this is the orchestration hub that probes the DSP, selects machine/topology/fw paths, initializes IPC/debug, boots firmware, registers DAI/component + machine drivers, and tears everything down.
- Risks/study notes: probe may run asynchronously if `SND_SOC_SOF_PROBE_WORK_QUEUE` is set; ops can be reinitialized after file-profile resolution changes IPC type; nocodec fallback is controlled by both config and debug flags.

## `sources/bpf-next/sound/soc/sof/debug.c`
- Purpose: generic SOF debugfs export, firmware memory-info IPC reader, and crash/IPC dump helpers.
- Important symbols: `snd_sof_debugfs_add_region_item_iomem()`, `snd_sof_debugfs_buf_item()`, `snd_sof_dbg_init()`, `snd_sof_dsp_dbg_dump()`, `snd_sof_handle_fw_exception()`.
- Dependencies: debugfs, PM runtime, optional cached debugfs reads behind `CONFIG_SND_SOC_SOF_DEBUG_ENABLE_DEBUGFS_CACHE`, SOF IPC debug message for memory usage.
- Integration role: exposes MMIO/buffer regions to userspace, records current `fw_state`, and centralizes optional vs mandatory dump policy.
- Risks/study notes: debugfs read path aligns to 32-bit boundaries and may reject D0-only regions while suspended unless caching is enabled; exception handler can hold device active to preserve crash context.

## `sources/bpf-next/sound/soc/sof/fw-file-profile.c`
- Purpose: resolve firmware/topology paths and IPC type, validate files, and implement IPC-version fallback policy.
- Important symbols: `sof_create_ipc_file_profile()`, `sof_file_profile_for_ipc_type()`, `sof_test_firmware_file()`, `sof_test_topology_file()`.
- Dependencies: firmware loader, SOF ext-manifest magic numbers for IPC3 vs IPC4, platform descriptor defaults, config flag `SND_SOC_SOF_ALLOW_FALLBACK_TO_NEWER_IPC_VERSION`.
- Integration role: converts user/platform overrides plus descriptor defaults into an effective load profile consumed by `core.c`, and may adjust IPC type based on actual firmware file magic.
- Risks/study notes: firmware existence and magic are only checked when generic loaders are used; fallback search order changes substantially with the newer-IPC fallback config.

## `sources/bpf-next/sound/soc/sof/imx/Kconfig`
- Purpose: Kconfig for NXP i.MX SOF support over Device Tree enumeration.
- Important configuration: hidden `SND_SOC_SOF_IMX_COMMON` selects SOF core, OF device support, IPC3, Xtensa, and compress; user-facing targets are `SND_SOC_SOF_IMX8` and `SND_SOC_SOF_IMX9`.
- Dependencies: `SND_SOC_SOF_OF`, ARM64/COMPILE_TEST, and platform-specific prerequisites such as `IMX_DSP`, `IMX_SCU`, `IMX_SCMI_LMM_DRV`.
- Integration role: controls whether `imx-common.o`, `imx8.o`, and `imx9.o` build.
- Risks/study notes: only IPC3 is selected here; OF enumeration is mandatory.

## `sources/bpf-next/sound/soc/sof/imx/Makefile`
- Purpose: build mapping for i.MX common helpers and platform-specific drivers.
- Important build logic: `snd-sof-imx-common-y := imx-common.o`; separate objects for `imx8.o` and `imx9.o`.
- Integration role: `CONFIG_SND_SOC_SOF_IMX_COMMON` emits `imx-common.o`, while platform configs add standalone objects for their DT drivers.
- Risks/study notes: object naming is slightly asymmetric (`snd-sof-imx-common-y` vs `obj-... += imx-common.o`), but the emitted object is straightforward.

## `sources/bpf-next/sound/soc/sof/imx/imx-common.c`
- Purpose: shared i.MX SOF backend for IPC transport, mailbox/panic dumping, power-management helpers, memory mapping, and common probe/remove logic.
- Important symbols: `imx8_get_registers()`, `imx8_dump()`, `imx_send_msg()`, `imx_probe()`, `sof_imx_ops`.
- Dependencies: NXP DSP IPC framework, clocks, PM domains, reserved memory, Xtensa panic format, SOF mailbox/block helpers.
- Integration role: registers the `"imx-dsp"` IPC device, maps memory regions from resources/reserved memory, wires common SOF ops, and delegates chip-specific core control through `imx_chip_ops`.
- Risks/study notes: `imx_get_window_offset()` returns a single chip-wide offset, not per-window IDs; request/reply handling uses external `imx_dsp_ipc` callbacks rather than SOF IRQ code.

## `sources/bpf-next/sound/soc/sof/imx/imx-common.h`
- Purpose: private i.MX SOF definitions for chip descriptors, chip ops, memory descriptors, helper macros, and ops accessors.
- Important content: `IMX_SOF_DEV_DESC` macro for concise `sof_dev_desc` definitions, DAI-entry macros, `imx_ipc_info`, `imx_chip_ops`, `imx_chip_info`, `imx_common_data`.
- Integration role: establishes the descriptor format consumed by `imx-common.c` and the DT-specific drivers.
- Risks/study notes: `get_chip_info(sdev)` macro hard-casts `desc->chip_info`; correctness depends on each DT driver storing an `imx_chip_info` there.

## `sources/bpf-next/sound/soc/sof/imx/imx8.c`
- Purpose: i.MX8-family DT driver and chip-specific control for multiple SoCs (`imx8`, `imx8x`, `imx8m`, `imx8ulp`).
- Important symbols: chip ops for run/reset/probe variants, DAI tables, `imx8_ops_init()`, chip-info structs, `sof_imx8_machs[]`, OF match table and platform driver.
- Dependencies: SCU/SMCCC/syscon/reset APIs depending on variant, shared `sof_imx_ops`, Xtensa arch ops, OF machine descriptors.
- Integration role: selects the correct chip-info/ops via OF compatible, defines default topology file per board compatible, and binds common i.MX backend to family-specific boot/reset mechanics.
- Risks/study notes: same machine table is reused across several SoCs; memory region names and boot/window offsets are fixed per chip-info; `imx8ulp` uniquely marks `has_dma_reserved`.

## `sources/bpf-next/sound/soc/sof/imx/imx9.c`
- Purpose: i.MX95 SOF DT driver using SCMI LMM control instead of older SCU paths.
- Important symbols: `imx95_dai[]`, `imx95_chip_probe()`, `imx95_core_kick()`, `imx95_core_shutdown()`, `imx95_chip_info`, OF match/driver.
- Dependencies: `linux/firmware/imx/sm.h`, shared i.MX common backend/macros.
- Integration role: sets M7 reset vector from the SRAM resource, boots/shuts down the firmware processor via SCMI operations, and provides a minimal single-DAI platform descriptor.
- Risks/study notes: only SRAM is mapped in `imx95_memory_regions`; unlike i.MX8 entries, `ipc_info.has_panic_code` is not set here in the visible code.
