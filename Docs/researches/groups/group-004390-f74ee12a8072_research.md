## `sources/bpf-next/sound/soc/sof/intel/pci-tgl.c`
- Purpose: PCI ID table and `sof_dev_desc` catalog for Tiger Lake family and related Intel HDA/SOF platforms (`tgl`, `tglh`, `ehl`, `adl*`, `rpl*`), then registration of the `snd_sof_pci_intel_tgl_driver`.
- Important symbols: multiple `static const struct sof_dev_desc` instances set machine tables, chip descriptors, IPC3/IPC4 support masks, firmware/library/topology search paths, nocodec topology names, and ops hooks (`&sof_tgl_ops`, `sof_tgl_ops_init`, `hda_ops_free`).
- Dependencies: relies on ACPI machine match tables from `sound/soc-acpi-intel-match.h`, chip descriptors from `tgl.c`, HDA PCI probe/remove/power management helpers from `hda.h` and `sof-pci-dev.h`.
- Integration role: this file is the platform-to-runtime binding layer; PCI ID selection chooses the exact chip info and firmware path layout without adding platform-specific probe logic here.
- Risks: platform differentiation is mostly table-driven, so wrong `chip_info`, firmware path, or `nocodec_tplg_filename` would misroute the whole boot path; `adl_desc`/`adln_desc` reuse `tgl_chip_info`, which is intentional in code but worth verifying when studying silicon differences.
- Study notes: compare per-platform `default_fw_path`/`default_lib_path`/`default_fw_filename` first; these are the most visible ABI/runtime knobs in this file.

## `sources/bpf-next/sound/soc/sof/intel/pci-tng.c`
- Purpose: Tangier PCI glue for older Atom-class SOF hardware, including low-level PCI probe, debugfs MMIO map, machine table, chip descriptor, and PCI driver registration.
- Important symbols: `tangier_pci_probe()` maps DSP/optional IMR BARs, enforces 31-bit DMA addressing, registers IRQ handlers, sets `SHIM_IMRX` interrupt mask bits, and initializes `sdev->dsp_box.offset`. `sof_tng_ops` wires Atom-specific run/reset/IRQ/IPC/machine ops. `tng_chip_info` and `tng_desc` describe the platform.
- Dependencies: uses Atom helpers (`atom_run`, `atom_reset`, `atom_send_msg`, `atom_machine_select`, etc.), generic mailbox/block IO from core SOF, register constants from `shim.h`, and generic PCI probe wrapper `sof_pci_probe`.
- Integration role: unlike `pci-tgl.c`, this file contains the platform probe body because Tangier needs special BAR arithmetic and DMA mask handling before generic SOF flows can run.
- Risks: BAR base is adjusted by subtracting `IRAM_OFFSET`; this is hardware-specific and easy to misunderstand. BIOS-supplied IMR base may be absent or bogus (`0x55aa55aa`/`0x0`), so behavior intentionally degrades. IRQ masking defaults to BUSY enabled / DONE disabled, which is important to the IPC protocol.
- Study notes: read `tangier_pci_probe()` alongside `sof_tng_ops`; it shows the minimum platform contract needed before generic IPC and machine registration work.

## `sources/bpf-next/sound/soc/sof/intel/ptl.c`
- Purpose: Panther Lake/WCL chip descriptors plus Panther Lake-specific microphone privacy handling layered on top of Lunar Lake ops setup.
- Important symbols: `sof_ptl_check_mic_privacy_irq()`, `sof_ptl_process_mic_privacy()`, `sof_ptl_set_mic_privacy()`, and workqueue callback `sof_ptl_mic_privacy_work()`; `sof_ptl_set_ops()` calls `sof_lnl_set_ops()` then injects `intel_configure_mic_privacy` into `struct sof_ipc4_fw_data`.
- Dependencies: HDA/SoundWire helpers from `hda.h`, `hda-ipc.h`, and mlink APIs (`hdac_bus_eml_*`); IPC4 private data from `ipc4-priv.h`; shared ACE register constants from `mtl.h` and `lnl.h`.
- Integration role: extends the common ACE/HDA stack with PTL-only mic privacy capability negotiation and interrupt handling, while `ptl_chip_info`/`wcl_chip_info` feed platform data into higher-level PCI descriptors elsewhere.
- Risks: mic privacy state is only read via SoundWire shim and only when `alt` plus `AZX_REG_ML_LEPTR_ID_SDW` match; wrong event routing would silently disable the feature. `INIT_WORK` occurs only when capability bits indicate enabled and not forced.
- Study notes: `ptl_chip_info` differs from `wcl_chip_info` mainly by core count and mic privacy hooks; that contrast shows which behaviors are PTL-only versus generic ACE 3.0.

## `sources/bpf-next/sound/soc/sof/intel/ptl.h`
- Purpose: small PTL-specific header for microphone privacy capability bit definitions and the `sof_ptl_set_ops()` declaration.
- Important symbols: `PTL_MICPVCP_DDZE_FORCED`, `PTL_MICPVCP_DDZE_ENABLED`, `PTL_MICPVCP_DDZLS_SDW`, and `PTL_MICPVCP_GET_SDW_MASK(x)`.
- Dependencies: depends on standard kernel bit macros (`BIT`, `GENMASK`) being available through includers.
- Integration role: isolates the firmware capability bitfield decoding used by `ptl.c`.
- Risks: mask/shift macros are ABI-sensitive; any firmware layout change would break interrupt mask programming.
- Study notes: this file is pure protocol metadata; pair it directly with `sof_ptl_set_mic_privacy()`.

## `sources/bpf-next/sound/soc/sof/intel/shim.h`
- Purpose: central Intel SHIM/register/bitfield header plus the key hardware descriptor struct `sof_intel_dsp_desc`.
- Important symbols: `enum sof_intel_hw_ip_version`, many BYT/BDW-era SHIM register offsets and bit definitions, PCI power-control register macros, `SOF_INTEL_PROCEN_FMT_QUIRK`, `struct sof_intel_dsp_desc`, `get_chip_info()`, and extern declarations for Tangier ops/chip info.
- Dependencies: consumers include platform files across Intel SOF; function pointers in `sof_intel_dsp_desc` reference many platform-specific helpers.
- Integration role: this is the main ABI/config structure passed through `sof_dev_desc->chip_info`; platform files populate it, and generic/probe code reads it to decide IPC registers, power sequencing, SoundWire handling, and core topology.
- Risks: this header mixes multiple hardware generations. Register names are reused across families but comments note behavior can differ, so direct macro reuse must be validated per IP version.
- Study notes: treat `sof_intel_dsp_desc` as the cross-file contract. Most Intel platform C files are just different initializers for this struct plus ops setup.

## `sources/bpf-next/sound/soc/sof/intel/skl.c`
- Purpose: Skylake/Kabylake HDA DSP ops initialization and chip descriptor definition.
- Important symbols: `skl_dsp_ipc_get_window_offset()`, `skl_dsp_ipc_get_mailbox_offset()`, exported mutable `sof_skl_ops`, `sof_skl_ops_init()`, and exported `skl_chip_info`.
- Dependencies: builds on `sof_hda_common_ops`, HDA IPC4 helpers (`hda_dsp_ipc4_*`), DAI helper `hda_set_dai_drv_ops()`, and IPC4 private state (`struct sof_ipc4_fw_data`).
- Integration role: converts common HDA ops into a Skylake-specific IPC4-capable ops table, sets manifest offset/mtrace type for cAVS 1.5 firmware, and exposes `skl_chip_info` for PCI descriptor users.
- Risks: `sof_skl_ops` is a global mutable struct copied from common ops at init time; callers must initialize before use. The code always allocates `sdev->private` for IPC4 metadata here.
- Study notes: this file is a good example of the “clone common ops, then override a few hooks” pattern reused by newer Intel platform files.

## `sources/bpf-next/sound/soc/sof/intel/telemetry.c`
- Purpose: parse IPC4 telemetry debug slot data and convert it into standard Xtensa oops/stack dumps.
- Important symbols: `sof_ipc4_intel_dump_telemetry_state()`, local `invalid_slot_msg`, allocation of `sof_ipc4_telemetry_slot_data`, `xtensa_arch_block`, and synthesized `snd_sof_ipc_dsp_oops_xtensa`.
- Dependencies: uses IPC4 debug-slot lookup, mailbox reads, Xtensa dump constants/types, and common crash dump helpers `sof_oops()` / `sof_stack()`.
- Integration role: bridges Intel IPC4 telemetry format into the generic SOF crash-dump machinery so failures can be reported uniformly.
- Risks: parsing is defensive but assumes the slot contains an Xtensa-style core dump with exact separators/header IDs/SOC ID. If firmware format drifts, dumps will be rejected rather than partially decoded.
- Study notes: the function is linear and validation-heavy; it is effectively a format adapter from telemetry mailbox bytes to `snd_sof_ipc_dsp_oops_xtensa`.

## `sources/bpf-next/sound/soc/sof/intel/telemetry.h`
- Purpose: declares Intel telemetry dump entry point and the packed firmware layout of `struct xtensa_arch_block`.
- Important symbols: `struct xtensa_arch_block` fields for SOC/version/toolchain, PC/exception registers, AR register array, and loop registers; `sof_ipc4_intel_dump_telemetry_state()`.
- Dependencies: includes `ipc4-telemetry.h` for outer telemetry structures and constants like `XTENSA_CORE_AR_REGS_COUNT`.
- Integration role: provides the on-wire sub-structure definition used by `telemetry.c` after mailbox reads.
- Risks: `__packed` layout is ABI-critical; any mismatch with firmware-written data corrupts parsing.
- Study notes: this header exposes the exact register payload expected in the telemetry slot.

## `sources/bpf-next/sound/soc/sof/intel/tgl.c`
- Purpose: Tiger Lake family HDA DSP ops initialization plus chip descriptors for TGL/TGL-H/EHL/ADL-S.
- Important symbols: debugfs map tables for IPC3 and IPC4, `tgl_dsp_core_get()/put()`, global `sof_tgl_ops`, `sof_tgl_ops_init()`, and chip descriptors `tgl_chip_info`, `tglh_chip_info`, `ehl_chip_info`, `adls_chip_info`.
- Dependencies: extends `sof_hda_common_ops`, uses CNL/HDA IPC3 and IPC4 handlers, power-state setters, ICCMAX boot helper, and SoundWire helpers/constants from HDA code.
- Integration role: provides the shared runtime behavior used by the PCI descriptor tables in `pci-tgl.c`; ops are selected dynamically by `sdev->pdata->ipc_type`.
- Risks: the same global `sof_tgl_ops` is mutated differently for IPC3 vs IPC4. The file allocates `sdev->private` only for IPC4 mode. Core power-up/down path delegates non-primary cores to IPC PM ops but hard-powers core 0 locally.
- Study notes: this is the main transition point between IPC3-era and IPC4-era HDA behavior on the same hardware family.

## `sources/bpf-next/sound/soc/sof/intel/tracepoints.c`
- Purpose: instantiate SOF Intel tracepoints and export `sof_intel_hda_irq`.
- Important symbols: `CREATE_TRACE_POINTS`, include of `<trace/events/sof_intel.h>`, `EXPORT_TRACEPOINT_SYMBOL(sof_intel_hda_irq)`.
- Dependencies: depends entirely on the generated trace event definitions.
- Integration role: provides the translation unit that emits tracepoint definitions so other code can trace or reference the exported symbol.
- Risks: minimal; mainly build/link plumbing.
- Study notes: this file exists for tracepoint instantiation, not runtime logic.

## `sources/bpf-next/sound/soc/sof/iomem-utils.c`
- Purpose: generic non-inlined MMIO, mailbox, and firmware block copy helpers used via `snd_sof_dsp_ops`.
- Important symbols: `sof_io_write/read/write64/read64`, `sof_mailbox_write/read`, `sof_block_write`, `sof_block_read`.
- Dependencies: standard Linux IO helpers, `snd_sof_dsp_get_bar_index()`, and device BAR mappings stored in `sdev->bar[]`.
- Integration role: shared transport primitives for many DSP implementations; platform ops tables point at these helpers instead of open-coding MMIO access.
- Risks: `sof_block_write()` handles tail bytes by read-modify-write of one 32-bit word and does an unaligned `*(u32 *)` read from source bytes; correct but ABI/arch assumptions deserve attention. BAR index lookup failure is surfaced directly.
- Study notes: `sof_block_write()` is the interesting piece; it preserves unaffected bytes when size is not 4-byte aligned.

## `sources/bpf-next/sound/soc/sof/ipc.c`
- Purpose: generic SOF IPC core: initialize per-device IPC backend, marshal TX state, dispatch reply completion, and free IPC resources.
- Important symbols: `sof_ipc_send_msg()`, `sof_ipc_tx_message()`, `sof_ipc_tx_message_no_pm()`, `sof_ipc_set_get_data()`, `snd_sof_ipc_get_reply()`, `snd_sof_ipc_reply()`, `snd_sof_ipc_init()`, `snd_sof_ipc_free()`.
- Dependencies: selects `ipc3_ops` or `ipc4_ops` by `sdev->pdata->ipc_type`; requires backend `sof_ipc_ops` to provide tx/rx/data/reply/fw-loader/pcm/tplg hooks.
- Integration role: backend-agnostic control plane. Higher layers call generic helpers; lower IPC version backends implement `struct sof_ipc_ops`.
- Risks: `sof_ipc_send_msg()` assumes caller holds `tx_mutex`; misuse would corrupt `ipc->msg` state. Init hard-fails if any mandatory backend hooks are missing.
- Study notes: read this first to understand the contract implemented by `ipc3.c`; almost every IPC3 function plugs into a check performed here.

## `sources/bpf-next/sound/soc/sof/ipc3-control.c`
- Purpose: IPC3 kcontrol transport, cache refresh, user-kcontrol get/put handlers, DSP-originated control notifications, and per-widget control setup.
- Important symbols: `sof_ipc3_set_get_kcontrol_data()`, `sof_ipc3_refresh_control()`, mixer/switch/enum/bytes get/put functions, `sof_ipc3_bytes_ext_put/get`, `snd_sof_update_control()`, `sof_ipc3_control_update()`, `sof_ipc3_widget_kcontrol_setup()`, `sof_ipc3_set_up_volume_table()`, and exported `tplg_ipc3_control_ops`.
- Dependencies: relies on widget/control lists in `sdev`, IPC `set_get_data` backend, PM runtime state, topology-owned `snd_sof_control` objects, and ALSA control private structs.
- Integration role: this is the IPC3 implementation behind topology control ops; it translates ALSA control actions into SOF component IPCs and keeps host-side caches coherent with DSP state.
- Risks: large control payloads depend on chunking logic in `ipc3.c`. Bytes controls keep rollback copies via `old_ipc_control_data`; that recovery path is important but only for set failures. Notification handling trusts control type/index matching within a widget.
- Study notes: the key split is cached control state vs live DSP refresh. `comp_data_dirty` is the visible mechanism tying them together.

## `sources/bpf-next/sound/soc/sof/ipc3-dtrace.c`
- Purpose: IPC3 DMA trace lifecycle management, debugfs exposure, filter parsing, host buffer synchronization, and suspend/resume/crash handling.
- Important symbols: `struct sof_dtrace_priv`, filter parsers (`trace_filter_parse_*`), `ipc3_trace_update_filter()`, debugfs fops for `filter` and `trace`, trace buffer availability/wait helpers, `ipc3_dtrace_enable/init/release/free`, `ipc3_dtrace_posn_update()`, `ipc3_dtrace_fw_crashed()`, and exported `ipc3_dtrace_ops`.
- Dependencies: SOF IPC3 trace commands, DMA buffer/page-table helpers, debugfs, PM runtime, firmware ABI version checks, and optional DSP-specific trace host callbacks from `ipc3-priv.h`.
- Integration role: backend implementation of `sof_ipc_fw_tracing_ops` for IPC3 devices; it turns firmware DMA trace into a readable debugfs stream and supports runtime trace filter updates.
- Risks: state machine (`DISABLED/STOPPED/INITIALIZING/ENABLED`) drives read semantics; bugs there could hang readers or drop EOF signaling. Filter input is string-parsed and capacity-estimated by delimiter counting. Old/new ABI handling changes command format and stop/free behavior.
- Study notes: trace reads are pull-based from debugfs, but freshness is driven by firmware position updates waking `trace_sleep`.

## `sources/bpf-next/sound/soc/sof/ipc3-loader.c`
- Purpose: IPC3 firmware validation, extended manifest parsing, and generic memcpy-based module loading into DSP memory blocks.
- Important symbols: manifest element handlers (`ipc3_fw_ext_man_get_*`), `ipc3_fw_ext_man_size()`, `sof_ipc3_fw_parse_ext_man()`, `sof_ipc3_parse_module_memcpy()`, `sof_ipc3_load_fw_to_dsp()`, `sof_ipc3_validate_firmware()`, and exported `ipc3_loader_ops`.
- Dependencies: firmware image format structs, SOF ABI/version helpers, block-write ops, optional platform-specific `load_module`, and manifest/platform extension parsers.
- Integration role: implements the `fw_loader` contract used by `snd_sof_ipc_init()` for IPC3 devices.
- Risks: many size/remaining checks guard against malformed firmware; module/block sizes must stay 32-bit aligned for the generic memcpy writer. Extended manifest parsing tolerates unknown element types but rejects bad sizes and incompatible versions.
- Study notes: there are two layers: validate file/header first, then optional extended manifest, then module-by-module transfer.

## `sources/bpf-next/sound/soc/sof/ipc3-pcm.c`
- Purpose: IPC3 PCM stream control and DAI-link fixup logic.
- Important symbols: `sof_ipc3_pcm_hw_free()`, `sof_ipc3_pcm_hw_params()`, `sof_ipc3_pcm_trigger()`, `ssp_dai_config_pcm_params_match()`, `sof_ipc3_pcm_dai_link_fixup()`, and exported `ipc3_pcm_ops`.
- Dependencies: SOF PCM lookup helpers, firmware ABI/version state, topology-derived DAI config data, and ALSA runtime/hw_params APIs.
- Integration role: converts ALSA PCM lifecycle events into SOF IPC3 stream commands and constrains backend hardware params using topology DAI metadata.
- Risks: format mapping is explicit and rejects unsupported formats. DAI fixup behavior is large and type-specific; unsupported or partially initialized `dai->private` leads to `-EINVAL`. Some trigger ordering is altered for HDA/AMD-SDW backends by mutating FE link trigger policy.
- Study notes: `sof_ipc3_pcm_dai_link_fixup()` is effectively a topology-to-ALSA constraint translator; `hw_params()` is the direct DSP stream contract.

## `sources/bpf-next/sound/soc/sof/ipc3-priv.h`
- Purpose: private IPC3 header declaring IPC3 backend ops and helper APIs, plus thin wrappers around optional DSP trace host callbacks.
- Important symbols: externs for `ipc3_pcm_ops`, `ipc3_tplg_ops`, `tplg_ipc3_control_ops`, `ipc3_loader_ops`, `ipc3_dtrace_ops`; helpers `sof_ipc3_get_ext_windows()`, `sof_ipc3_get_cc_info()`, `sof_ipc3_validate_fw_version()`, `ipc3_dtrace_posn_update()`, `sof_ipc3_do_rx_work()`, and inline `sof_dtrace_host_*` wrappers.
- Dependencies: depends on `sof-priv.h` types and on `sdev->pdata->desc->ops` exposing optional trace callbacks.
- Integration role: shared declaration surface across `ipc3.c`, loader/control/topology/trace files.
- Risks: the inline trace wrappers silently return 0 if platform ops omit trace hooks; callers must treat that as “feature absent” rather than success with full functionality.
- Study notes: this file shows the modular decomposition of IPC3 into PCM/topology/control/loader/tracing pieces.

## `sources/bpf-next/sound/soc/sof/ipc3-topology.c`
- Purpose: IPC3 topology parser/builder for widgets, controls, pipelines, routes, DAI configs, manifest ABI checks, suspend/resume pipeline rebuild/teardown, and event binding.
- Important symbols: token tables (`*_tokens`, `ipc3_token_list`), widget alloc/setup helpers (`sof_comp_alloc()`, `sof_ipc3_widget_setup_comp_*`), process mapping, DAI link loaders (`sof_link_*_load`), control loaders (`sof_ipc3_control_load_*`), keyword-detect DAPM event flow, pipeline setup/teardown helpers, DAI config runtime updater `sof_ipc3_dai_config()`, manifest parser `sof_ipc3_parse_manifest()`, and exported `ipc3_tplg_ops`.
- Dependencies: ALSA topology objects, SOF token parsing helpers, IPC message structs, runtime widget/route/PCM/DAI lists, firmware ABI version info, and control ops from `ipc3-control.c`.
- Integration role: this is the main IPC3 topology engine: it transforms topology binary metadata into IPC objects, sends them to DSP, and manages their lifecycle across suspend/resume and dynamic pipeline cases.
- Risks: very stateful. Widget `private` payload shape depends on widget type; use counts and `dynamic_pipeline_widget` flags affect suspend/resume behavior; DAI config behavior changes with firmware ABI. Control/private blob validation is strict and failure-prone if topology data is inconsistent.
- Study notes: the file breaks into three themes: token decoding, object construction, and lifecycle management. `tplg_ipc3_widget_ops` and `ipc3_tplg_ops` are the quickest map of its surface area.

## `sources/bpf-next/sound/soc/sof/ipc3.c`
- Purpose: full IPC3 transport backend: TX/RX, reply parsing, FW ready handling, runtime notifications, large control chunking, PM IPC helpers, and registration of `ipc3_ops`.
- Important symbols: verbose logger `ipc3_log_header()`, `sof_ipc3_get_reply()`, `ipc3_wait_tx_done()`, `sof_ipc3_tx_msg()`, `sof_ipc3_set_get_data()`, FW metadata helpers `sof_ipc3_get_ext_windows()` / `sof_ipc3_get_cc_info()` / `sof_ipc3_validate_fw_version()`, `ipc3_fw_ready()`, RX handlers (`ipc3_stream_message()`, `ipc3_comp_notification()`, `ipc3_trace_message()`, `sof_ipc3_do_rx_work()`, `sof_ipc3_rx_msg()`), PM helpers (`sof_ipc3_set_core_state()`, `sof_ipc3_ctx_save/restore()`, `sof_ipc3_set_pm_gate()`), and exported `ipc3_ops`.
- Dependencies: generic IPC core in `ipc.c`, topology/PCM/tracing/loader ops, mailbox/block-read helpers, firmware window metadata, client dispatcher, and DSP power-state APIs.
- Integration role: concrete implementation of `struct sof_ipc_ops` for IPC type 3, plugged into `snd_sof_ipc_init()`.
- Risks: reply buffer sizing and timeout handling are critical; timeouts trigger firmware exception handling. Large control transfers are chunked manually and depend on correct header sizing/type selection. First-boot logic gates version checks, window parsing, and reply-buffer allocation.
- Study notes: `ipc3_ops` at the bottom is the summary. The transport path is `sof_ipc_tx_message()` -> `sof_ipc3_tx_msg()` -> `sof_ipc_send_msg()` plus IRQ-driven reply completion handled via RX path and `snd_sof_ipc_reply()`.
