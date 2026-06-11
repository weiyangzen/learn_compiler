## `sources/bpf-next/sound/soc/sof/intel/Kconfig`
- Purpose: top-level Kconfig for Intel SOF platform enablement, splitting ACPI Atom/Broadwell paths from PCI HDA/cAVS/ACE paths and exposing optional HDA link, HDA codec, and SoundWire support.
- Important symbols: `SND_SOC_SOF_INTEL_TOPLEVEL` gates the subtree; `SND_SOC_SOF_INTEL_COMMON` pulls in core SOF/ACPI/Xtensa/Intel machine support; per-platform symbols (`SND_SOC_SOF_BAYTRAIL`, `..._BROADWELL`, `..._APOLLOLAKE`, `..._CANNONLAKE`, `..._LUNARLAKE`, etc.) select shared intermediate configs like `SND_SOC_SOF_INTEL_SKL`, `..._APL`, `..._CNL`, `..._MTL`, `..._LNL`.
- Configuration dependencies: ACPI-only platforms sit under `if SND_SOC_SOF_ACPI`; HDA-era platforms sit under `if SND_SOC_SOF_PCI`; `SND_SOC_SOF_HDA_GENERIC` in turn unlocks user-visible `SND_SOC_SOF_HDA_LINK` and `SND_SOC_SOF_HDA_AUDIO_CODEC`; SoundWire is guarded by `ACPI && SOUNDWIRE` plus module/built-in consistency checks.
- Integration role: this file defines the build graph consumed by the local `Makefile`, and encodes platform family inheritance through `select` chains rather than user-facing menus for most internal pieces.
- Risks/study notes: many symbols are intentionally non-user-selectable, so tracing effective enablement requires following `select` chains; several platforms select both `IPC3` and `IPC4`, meaning runtime code must branch on `sdev->pdata->ipc_type`; comments also document support quality differences, e.g. Broadwell marked limited and Skylake/KabyLake intended for developers.

## `sources/bpf-next/sound/soc/sof/intel/Makefile`
- Purpose: maps Kconfig symbols to object lists for Intel SOF ACPI, Atom, HDA-common, HDA-codec, and PCI platform modules.
- Important objects: `snd-sof-intel-hda-common-y` aggregates core HDA plumbing (`hda-loader.o`, `hda-stream.o`, `hda-dsp.o`, `hda-ipc.o`, `telemetry.o`, `tracepoints.o`); `snd-sof-intel-hda-generic-y` adds generic HDA platform glue; per-platform objects pair transport-specific stubs like `pci-cnl.o` with platform descriptors like `cnl.o`.
- Configuration dependencies: `obj-$(CONFIG_...)` lines mirror Kconfig intermediate symbols, so family selectors such as `CONFIG_SND_SOC_SOF_INTEL_CNL` build a shared module for Cannonlake/Coffeelake/Cometlake class hardware.
- Integration role: the file makes clear that many visible per-SoC Kconfig options collapse onto fewer compiled implementations, especially for HDA-era platforms.
- Risks/study notes: object grouping matters for exported symbol namespaces and link visibility; `hda-probes.o` is conditional within `snd-sof-intel-hda-common`, so debug probe support is compiled into the common HDA object only when enabled.

## `sources/bpf-next/sound/soc/sof/intel/apl.c`
- Purpose: Apollo Lake / Gemini Lake HDA platform specialization layered on top of shared HDA ops.
- Important symbols: global mutable `struct snd_sof_dsp_ops sof_apl_ops`; `sof_apl_ops_init()` clones `sof_hda_common_ops` then patches IPC3 vs IPC4 callbacks; `apl_chip_info` describes core count, IPC registers, SSP layout, quirks, and platform string `"apl"`.
- Dependencies: relies on shared HDA helpers from `hda.h` and common SOF IPC4 state from `ipc4-priv.h`; IPC4 mode allocates `struct sof_ipc4_fw_data`, sets manifest offset `SOF_MAN4_FW_HDR_OFFSET`, trace type `SOF_IPC4_MTRACE_INTEL_CAVS_1_5`, and library loader callback.
- Integration role: runtime init decides whether APL behaves like legacy IPC3 or IPC4, then registers DAI ops and debugfs BAR mappings for the rest of the stack.
- Risks/study notes: `sof_apl_ops` is global state mutated per-device init, so review for multi-device/thread-safety assumptions; `sdev->private` allocation only happens for IPC4 and must be freed by the matching teardown path elsewhere.

## `sources/bpf-next/sound/soc/sof/intel/atom.c`
- Purpose: reusable Atom-era DSP transport/control implementation shared by Baytrail/Cherrytrail/Merrifield-style drivers.
- Important symbols: exported IRQ path (`atom_irq_handler`, `atom_irq_thread`), IPC send/data-window helpers, reset/run helpers, debug dump path `atom_dump`, machine selection `atom_machine_select`, DAI table `atom_dai`, and machine-parameter helper `atom_set_mach_params`.
- Dependencies: uses mailbox IO and DSP register helpers from the core SOF layer, Atom register/macros from `shim.h` and `atom.h`, ACPI machine matching, and Intel BYT-CR quirk detection from `soc-intel-quirks.h`.
- Integration role: encapsulates the low-level Atom doorbell protocol and common machine-driver wiring so platform wrappers like `byt.c` only provide descriptors/debug maps/probe policy.
- Risks/study notes: reply and notification handling depends on careful DONE/BUSY masking/unmasking; topology filename rewriting for BYT-CR assumes `.tplg` extension and only swaps SSP suffix; `atom_dai` exposes six SSP DAIs even though specific platforms may advertise fewer via `num_drv`.

## `sources/bpf-next/sound/soc/sof/intel/atom.h`
- Purpose: Atom-family hardware layout header defining DSP memory/peripheral offsets, BAR indices, panic extraction, and shared function prototypes.
- Important symbols: memory map constants (`IRAM_OFFSET`, `DRAM_OFFSET`, `MBOX_OFFSET`, `EXCEPT_OFFSET`), SSP/DMAC offsets, `PANIC_OFFSET(x)`, BAR IDs (`DSP_BAR`, `PCI_BAR`, `IMR_BAR`), and declarations for the exported Atom helpers and `atom_dai`.
- Dependencies: consumed by Atom-family C files such as `atom.c` and `byt.c`; assumes generic kernel helpers/macros like `GENMASK_ULL` and SOF device types are available through including translation units.
- Integration role: centralizes ABI-relevant register offsets and mailbox layout so multiple platform drivers share one definition of the Atom DSP address space.
- Risks/study notes: constants are hardware contract, so mismatches are high-impact; `atom_get_window_offset()` currently always returns `MBOX_OFFSET`, signaling a very simple window model compared with HDA-era windowed SRAM.

## `sources/bpf-next/sound/soc/sof/intel/bdw.c`
- Purpose: Broadwell-specific ACPI platform driver with its own MMIO mapping, power sequencing, IPC handling, DAI table, and `snd_sof_dsp_ops`.
- Important symbols: `bdw_set_dsp_D0()` performs the main platform bring-up sequence; IRQ/mailbox helpers (`bdw_irq_handler`, `bdw_irq_thread`, `bdw_send_msg`); `sof_bdw_ops`; `bdw_chip_info`; ACPI descriptor `sof_acpi_broadwell_desc`; module driver `snd_sof_acpi_intel_bdw_driver`.
- Dependencies: uses generic SOF block/mailbox helpers, Xtensa arch ops, ACPI machine tables, and platform resources for LPE and PCI config windows.
- Integration role: unlike later HDA-common platforms, Broadwell is mostly self-contained: probe maps resources, requests IRQ, sets DMA mask, and hands a custom ops table to the generic SOF ACPI probe.
- Risks/study notes: power sequencing is register-heavy and timing-sensitive; Broadwell IPC is separate from later HDA common IPC code; probe uses direct `devm_ioremap` from platform resources, so resource indices in the descriptor are part of the platform contract.

## `sources/bpf-next/sound/soc/sof/intel/byt.c`
- Purpose: ACPI wrappers for Baytrail and Cherrytrail/Braswell that reuse Atom transport logic but supply platform descriptors, debug maps, suspend/resume behavior, and ACPI match/probe policy.
- Important symbols: debug maps `byt_debugfs` and `cht_debugfs`; shared probe `byt_acpi_probe`; ops tables `sof_byt_ops` and `sof_cht_ops`; descriptors `sof_acpi_baytrail{,cr}_desc` and `sof_acpi_cherrytrail_desc`; ACPI driver `snd_sof_acpi_intel_byt_driver`.
- Dependencies: relies on `atom.c` exports for IRQ, IPC, run/reset, machine selection, and debug dump; pulls in BYT-CR quirk detection to swap descriptors/IRQ index.
- Integration role: this file is the glue from ACPI-enumerated devices to the generic Atom engine, selecting the right firmware/topology filenames, SSP count, and debug register map per chip family.
- Risks/study notes: probe tolerates BIOSes with missing/invalid IMR mappings; `sof_byt_ops` advertises only 3 DAIs while `sof_cht_ops` advertises 6 from the shared `atom_dai` array; suspend/remove hard-reset the DSP and disable interrupts aggressively.

## `sources/bpf-next/sound/soc/sof/intel/cnl.c`
- Purpose: Cannonlake-class HDA IPC specialization supporting both IPC3 and IPC4, plus JasperLake’s special reuse of Cannonlake ops.
- Important symbols: IPC threads `cnl_ipc_irq_thread` and `cnl_ipc4_irq_thread`; send paths `cnl_ipc_send_msg` and `cnl_ipc4_send_msg`; debug dumps `cnl_ipc_dump`/`cnl_ipc4_dump`; global mutable ops `sof_cnl_ops`; init hook `sof_cnl_ops_init`; chip descriptors `cnl_chip_info` and `jsl_chip_info`.
- Dependencies: built on shared HDA/common IPC helpers, IPC4 message structs, tracepoints, and `struct sof_intel_hda_dev` delayed-send state.
- Integration role: this is the main sideband-IPC implementation for cAVS 1.8+/2.0 HDA platforms, overriding only the transport/power-state parts while inheriting most shared HDA behavior.
- Risks/study notes: both IPC generations use delayed retransmit via `delayed_ipc_tx_msg` when TX is busy; compact IPC compression exists only for `PM_GATE`; JasperLake is intentionally described here, not in `icl.c`, due to different core-count/power-up assumptions.

## `sources/bpf-next/sound/soc/sof/intel/ext_manifest.h`
- Purpose: declares Intel cAVS-specific extended-manifest data structures layered on top of generic SOF extended manifests.
- Important symbols: `enum sof_cavs_config_elem_type` defines token IDs for LPRO and inbox/outbox sizing; `struct sof_ext_man_cavs_config_data` is a packed header plus flexible array of `struct sof_config_elem`.
- Dependencies: includes generic `<sound/sof/ext_manifest.h>` types and is consumed by loader code that parses platform extension elements.
- Integration role: this header defines the on-disk/in-memory schema for unsigned Intel-specific firmware metadata that influences runtime configuration after firmware load.
- Risks/study notes: comments explicitly note this binary region is not signed; the packed flexible-array format is ABI-sensitive and any parser must validate sizes carefully.

## `sources/bpf-next/sound/soc/sof/intel/hda-bus.c`
- Purpose: initializes and tears down the SOF-managed HD-audio bus abstraction, with optional codec-aware link-power integration.
- Important symbols: `sof_hda_bus_init()` and `sof_hda_bus_exit()`; when codec support is enabled, private helpers `update_codec_wake_enable()`, `sof_hda_bus_link_power()`, and `bus_core_ops`.
- Dependencies: conditional on `CONFIG_SND_SOC_SOF_HDA_LINK` and `..._HDA_AUDIO_CODEC`; uses ALSA HD-audio ext bus helpers and optional codec extension ops from `hdac_hda`.
- Integration role: sets up the `hdac_bus` embedded in the SOF device so later controller, codec, and stream code can use a consistent bus instance whether or not real HDA link support is compiled in.
- Risks/study notes: wake-enable handling is coupled to link power state and i915 display-power references; the non-HDA-link fallback manually zeroes and initializes only a minimal bus subset.

## `sources/bpf-next/sound/soc/sof/intel/hda-codec.c`
- Purpose: manages discovery, module binding, wake behavior, command I/O, and teardown of legacy HD-audio codecs behind the SOF HDA controller.
- Important symbols: module param `codec_mask`; codec probing path `hda_codec_probe_bus()`/`hda_codec_probe()`; wake helpers `hda_codec_jack_wake_enable()` and `hda_codec_jack_check()`; command I/O helpers; i915-specific helpers `hda_codec_i915_init/exit/display_power`.
- Dependencies: heavily conditional on `CONFIG_SND_SOC_SOF_HDA_AUDIO_CODEC` and optionally `CONFIG_SND_HDA_CODEC_HDMI`; uses HD-audio core, i915 audio-component hooks, and SOF nocodec debug flag checks.
- Integration role: this is the bridge from the SOF HDA controller to legacy codec drivers, including dynamic module loading and command ring management.
- Risks/study notes: probe retries verb-based vendor-ID reads before instantiating codecs; many paths short-circuit under forced nocodec mode; `ret == 0` from driver attach is treated as failure to ensure codecs without bound drivers do not stay half-initialized.

## `sources/bpf-next/sound/soc/sof/intel/hda-common-ops.c`
- Purpose: defines the shared `snd_sof_dsp_ops` template for Skylake-and-newer generic HDA platforms.
- Important symbols: exported constant `sof_hda_common_ops` containing probe/remove, mailbox/block IO, machine registration, debug dump, PCM stream operations, firmware loading, manifest parsing, trace hooks, IPC client registration, PM ops, and default DAI array `skl_dai`.
- Dependencies: every field points at helpers implemented elsewhere in the Intel SOF HDA subtree, especially `hda-dsp.c`, `hda-ipc.c`, and `hda-dai.c`.
- Integration role: platform-specific files like `apl.c` and `cnl.c` clone this table and patch only the transport/platform deltas, which makes it the behavioral baseline for HDA platforms.
- Risks/study notes: because platform files often `memcpy()` this table into mutable globals, understanding overrides requires reading both this base table and the per-platform init function.

## `sources/bpf-next/sound/soc/sof/intel/hda-ctrl.c`
- Purpose: low-level HDA controller capability discovery, reset/init/stop flow, and clock/power-gating control.
- Important symbols: `hda_dsp_ctrl_link_reset()`, `hda_dsp_ctrl_get_caps()`, `hda_dsp_ctrl_ppcap_enable()`, `hda_dsp_ctrl_clock_power_gating()`, `hda_dsp_ctrl_init_chip()`, and `hda_dsp_ctrl_stop_chip()`.
- Dependencies: uses the initialized `hdac_bus`, HDA register definitions, HDA codec helper entry points, MLINK helpers, and SOF PCI/DSP register accessors.
- Integration role: this file brings the host-side HDA controller to a usable state before codec probing, stream programming, or DSP IPC can work, and tears it back down on suspend/shutdown.
- Risks/study notes: capability walking depends on hardware-reported linked-list offsets and a bounded `SOF_HDA_MAX_CAPS` loop; init/stop sequence mixes codec wake, reset, interrupt, command-ring, and position-buffer programming, so ordering is critical.

## `sources/bpf-next/sound/soc/sof/intel/hda-dai-ops.c`
- Purpose: selects and implements per-widget DMA/link operation tables used by HDA/SSP/DMIC/SoundWire back-end DAIs, with separate IPC3, IPC4, chain-DMA, and dspless variants.
- Important symbols: many `struct hda_dai_widget_dma_ops` instances (`hda_ipc4_dma_ops`, `ssp_ipc4_dma_ops`, `hda_ipc3_dma_ops`, dspless variants); stream assignment helpers like `hda_link_stream_assign()`; trigger helpers `hda_trigger()`, `hda_ipc4_pre_trigger()`, `hda_ipc4_post_trigger()`; selector `hda_select_dai_widget_ops()`.
- Dependencies: requires HDA link support, SOF IPC4 pipeline/copy infrastructure, HD-audio ext stream APIs, and widget/private data types from the wider SOF topology layer.
- Integration role: this is the policy layer that decides how a DAI widget maps to host/link DMA resources and whether trigger sequencing must include IPC4 pipeline state transitions.
- Risks/study notes: behavior differs materially by `ipc_type`, `dspless_mode_selected`, DAI type, and hardware generation; chain-DMA availability is intentionally restricted; pipeline `started_count` and `skip_during_fe_trigger` mutate IPC4 state, so trigger ordering matters.

## `sources/bpf-next/sound/soc/sof/intel/hda-dai.c`
- Purpose: top-level DAI configuration and ALSA DAI ops wiring for HDA-era SOF platforms, including HDA-link DAIs, non-HDA IPC4 DAIs, SoundWire channel mapping, and driver-op assignment.
- Important symbols: `hda_dai_config()`, `hda_dai_hw_params()`, `hda_dai_trigger()`, `sdw_hda_dai_hw_params()`, `hda_set_dai_drv_ops()`, `hda_ops_free()`, exported DAI array `skl_dai`, and suspend helper `hda_dsp_dais_suspend()`.
- Dependencies: consumes the op tables selected in `hda-dai-ops.c`, IPC4 copier/TLV structures, NHLT helpers, HDA ext stream APIs, and topology widget metadata.
- Integration role: it binds DAI driver entries to the right ALSA ops at runtime and performs the actual SOF/host/channel programming during hw_params/trigger/free.
- Risks/study notes: runtime selection mixes string matching on DAI names, IPC type, and hardware version; `hda_use_tplg_nhlt` changes whether IPC4 uses BIOS NHLT or topology-supplied data; SoundWire path duplicates DMA TLV config across multiple CPU DAIs in the same link.

## `sources/bpf-next/sound/soc/sof/intel/hda-dsp.c`
- Purpose: core HDA DSP control and power-management implementation: core power/reset/run, DSP power states, suspend/resume, interrupt gating, ROM/FW state decoding, and SoundWire interrupt helpers.
- Important symbols: core control APIs (`hda_dsp_core_*`, `hda_dsp_enable_core`), power-state setters (`hda_dsp_set_power_state_ipc3/ipc4`), suspend/resume/runtime PM entry points, `hda_dsp_d0i3_work`, state dump helpers, and SoundWire helpers like `hda_sdw_int_enable()`.
- Dependencies: relies on `struct sof_intel_dsp_desc` hardware descriptors, HDA controller helpers, IPC PM ops, PCI state handling, stream lists, and SoundWire context embedded in `struct sof_intel_hda_dev`.
- Integration role: this is the central lifecycle engine for HDA platforms; shared ops tables point most PM, debug, and core-management callbacks here.
- Risks/study notes: D0I0/D0I3/D3 transitions are heavily constrained and differ slightly between IPC3 and IPC4; many paths branch on `dspless_mode_selected`; ROM/FW state decoding tables are ABI-like documentation for failure analysis and should be read alongside boot code.

## `sources/bpf-next/sound/soc/sof/intel/hda-ipc.c`
- Purpose: generic HDA IPC transport for cAVS 1.5-style platforms, plus generic IPC4 transport support, mailbox offset helpers, and IRQ/status dump utilities.
- Important symbols: send paths `hda_dsp_ipc_send_msg()` and `hda_dsp_ipc4_send_msg()`; IRQ threads `hda_dsp_ipc_irq_thread()` and `hda_dsp_ipc4_irq_thread()`; reply helper `hda_dsp_ipc_get_reply()`; busy check `hda_ipc4_tx_is_busy()`; mailbox/window helpers and dump helpers.
- Dependencies: uses HDA register definitions, tracepoints, SOF IPC core, HDA delayed D0I3 work scheduling, and telemetry dump hooks for IPC4.
- Integration role: shared HDA platforms use this as the default IPC transport unless overridden by sideband-IPC variants like `cnl.c`.
- Risks/study notes: special-case reply synthesis for `PM_CTX_SAVE` and `PM_GATE` avoids mailbox reads after memory windows power off; IPC4 path queues one delayed message when TX is busy; `hda_check_ipc_irq()` also handles CLDMA completion wakeups, not just mailbox IPC.

## `sources/bpf-next/sound/soc/sof/intel/hda-ipc.h`
- Purpose: defines shared HDA compact-IPC bit layout and PM-gate payload flags, plus Cannonlake IPC function declarations.
- Important symbols: primary-register flags `HDA_IPC_MSG_COMPACT`, `HDA_IPC_RSP`, type helpers `HDA_IPC_TYPE()`, PM message selector `HDA_IPC_PM_GATE`, and payload flags `HDA_PM_NO_DMA_TRACE`, `HDA_PM_PCG`, `HDA_PM_PPG`, `HDA_PM_PG_STREAMING`.
- Dependencies: consumed by IPC send paths in `cnl.c` and power-management code in `hda-dsp.c`.
- Integration role: acts as the narrow contract for compact PM_GATE IPC encoding between driver and firmware.
- Risks/study notes: comments explicitly map the “primary” and “secondary” logical registers across cAVS 1.5 vs sideband IPC hardware, which is important when tracing platform-specific IPC code.

## `sources/bpf-next/sound/soc/sof/intel/hda-loader-skl.c`
- Purpose: Skylake-specific fallback code loader using a simplified CLDMA stream setup rather than the generic HDA loader path.
- Important symbols: BDLE builder `cl_skl_cldma_setup_bdle()`, CLDMA stream/control helpers, ROM/core init `cl_dsp_init_skl()`, firmware copy loop `cl_skl_cldma_copy_to_buf()`, and boot entry `hda_dsp_cl_boot_firmware_skl()`.
- Dependencies: uses direct HDA stream descriptor programming, DMA buffers, generic core-control helpers from `hda-dsp.c`, and ROM status polling via the platform chip descriptor.
- Integration role: provides a platform-specific firmware boot implementation for the Skylake PCI module listed in the Makefile (`hda-loader-skl.o` alongside `skl.o`/`pci-skl.o`).
- Risks/study notes: the implementation assumes one physically contiguous DMA fragment and firmware size bounded by `HDA_SKL_CLDMA_MAX_BUFFER_SIZE` chunking; failure paths dump debug state and explicitly reset/power down cores.

## `sources/bpf-next/sound/soc/sof/intel/hda-loader.c`
- Purpose: generic HDA firmware/library loader and IMR-boot orchestrator for later Intel HDA platforms, plus parser for Intel cAVS extended-manifest config data.
- Important symbols: `cl_dsp_init()` for ROM bootstrap; code-loader stream helpers `hda_cl_prepare()`, `hda_cl_trigger()`, `hda_cl_cleanup()`, `hda_cl_copy_fw()`; main boot entry `hda_dsp_cl_boot_firmware()`; ICCMAX variant; IPC4 library loader `hda_dsp_ipc4_load_library()`; manifest parser `hda_dsp_ext_man_get_cavs_config_data()`.
- Dependencies: uses HDA ext streams, firmware payload offsets from `sdev->basefw`, chip descriptor callbacks like `cl_init`, and the extended-manifest types from `ext_manifest.h`.
- Integration role: this is the normal firmware boot path for shared HDA-common platforms and the runtime library loader for IPC4 firmware.
- Risks/study notes: boot path supports IMR restore, persistent DMA buffers, retry loops, and SoundWire wake processing; persistent CL buffer reuse can skip re-copying base firmware but must be invalidated after library loads; extended-manifest parsing only consumes a small token subset and validates element count from the header size.
