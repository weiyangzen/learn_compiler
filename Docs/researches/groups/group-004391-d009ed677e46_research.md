## `sources/bpf-next/sound/soc/sof/ipc4-control.c`
- Purpose: IPC4 ALSA kcontrol implementation for volume, switch, enum, and bytes controls; translates cached control state into `set_get_data()` IPCs and handles FW-to-user notifications.
- Important symbols: `sof_ipc4_set_get_kcontrol_data()` centralizes widget lookup, instance-id patching, setup mutex handling, and backup restore on failed set; `sof_ipc4_set_volume_data()` optimizes equal-channel volume updates; `sof_ipc4_refresh_*()` lazily reloads dirty cached state; `sof_ipc4_control_update()` consumes FW notifications and updates local caches / emits `snd_ctl_notify_one()`.
- Dependencies/configuration: relies on `snd_sof_control`, `snd_sof_widget`, `snd_sof_dev`, `sof_ipc4_control_data`, `sof_abi_hdr`, IPC4 param-id macros from `ipc4-topology.h`/IPC headers, runtime power state, and `sdev->widget_list`/`kcontrol_list`.
- Integration role: this is the control-side bridge between topology-created controls and live DSP module instances; `tplg_ipc4_control_ops` exports the full vtable used by topology/ALSA glue.
- Risks and study notes: repeated linear widget/control list scans are correctness-first but O(n); bytes paths are heavily size-checked yet depend on topology-provided `max_size`; backup/restore only exists for ext-bytes put path; `comp_data_dirty` is the key cache coherency flag to follow when reading volatile controls.

## `sources/bpf-next/sound/soc/sof/ipc4-fw-reg.h`
- Purpose: ABI header for the firmware “fw registers” shared-memory layout used for timestamps, peak volume, LLP readings, ROM status, and per-core/per-pipeline status.
- Important symbols: `struct sof_ipc4_fw_registers` is the top-level layout; subrecords include `sof_ipc4_pipeline_registers`, `sof_ipc4_peak_volume_regs`, `sof_ipc4_llp_reading[_extended|_slot]`; `SOF_IPC4_FW_REGS_ABI_VER` gates compatibility checks.
- Dependencies/configuration: pure layout/macros header using kernel integer types and bit macros; all structs are `__packed __aligned(4)` so binary layout stability matters.
- Integration role: consumed by PCM delay/timestamp code and any mailbox readers that interpret `fw_info_box` / debug windows.
- Risks and study notes: array slot counts are compile-time ABI contracts; any FW/driver mismatch will silently misread mailbox data unless `abi_ver` is checked first; `SOF_IPC4_INVALID_STREAM_POSITION` is the sentinel to watch in timestamp logic.

## `sources/bpf-next/sound/soc/sof/ipc4-loader.c`
- Purpose: parses IPC4 firmware manifests, tracks base firmware and external libraries, supports split releases, runtime library loading by UUID, and queries booted FW configuration.
- Important symbols: `sof_ipc4_fw_parse_ext_man()` validates ext-manifest/header/module tables and populates `sof_ipc4_fw_library`; `sof_ipc4_complete_split_release()` loads optional `openmodules`/`debug` libraries; `sof_ipc4_find_module_by_uuid()` searches loaded libs then lazily loads a UUID-named external library; `sof_ipc4_query_fw_configuration()` decodes tuple-based FW/HW config replies.
- Dependencies/configuration: depends on firmware file formats from `ext_manifest4.h`, IPC tuple/header definitions, `xarray` storage in `sof_ipc4_fw_data`, platform callback `load_library`, and `sdev->ipc->ops->set_get_data`.
- Integration role: this is the discovery and lifecycle layer for IPC4 modules before topology code can bind widgets to module UUIDs; it also seeds runtime limits like `max_libs_count`, `max_num_pipelines`, and trace mailbox size.
- Risks and study notes: parser is defensive on bounds but still trusts some manifest semantics after size checks; `validate_firmware()` is currently a stub; split-release naming assumes `.ri` basename conventions; module IDs are rewritten with library ID bits via `SOF_IPC4_MOD_LIB_ID_SHIFT`.

## `sources/bpf-next/sound/soc/sof/ipc4-mtrace.c`
- Purpose: implements IPC4 firmware log tracing (“mtrace”) over debug slots and exposes per-core log streams plus runtime logging controls via debugfs.
- Important symbols: `sof_mtrace_priv`/`sof_mtrace_core_data` hold global and per-core state; `ipc4_mtrace_enable()` programs system time and log enable state; `sof_mtrace_find_core_slots()` maps debug slot descriptors to cores; `sof_ipc4_mtrace_update_pos()` refreshes DSP write pointers; debugfs file ops stream `[avail][payload]` chunks from shared slots.
- Dependencies/configuration: depends on debugfs, mailbox read/write helpers, FW config values (`mtrace_log_bytes`, `mtrace_type`), IPC4 FW param IDs, waitqueues/mutexes, and debug slot constants/macros.
- Integration role: plugs into `ipc4_mtrace_ops` for init/free/suspend/resume/crash handling and provides the observable FW trace path for diagnostics.
- Risks and study notes: read path is ring-buffer sensitive and assumes 4-byte alignment of DSP write pointer; `slot_offset` may arrive late, handled via `delayed_pos_update`; only one opener per core file is allowed; if tracing init fails the code intentionally degrades without blocking audio.

## `sources/bpf-next/sound/soc/sof/ipc4-pcm.c`
- Purpose: IPC4 PCM runtime control: pipeline state transitions, chained-DMA special handling, DAI hw_param fixups, and playback delay/pointer reporting from FW registers or host-visible counters.
- Important symbols: `sof_ipc4_set_multi_pipeline_state()` batches trigger IPCs; `sof_ipc4_trigger_pipelines()` orders pause/run/reset by pipeline priority and reference counts; `sof_ipc4_chain_dma_trigger()` handles the no-DSP-processing path; `sof_ipc4_pcm_pointer()` computes host-vs-link delay using `sof_ipc4_timestamp_info`.
- Dependencies/configuration: uses topology-created `snd_sof_pipeline` lists, `pipeline_state_mutex`, FW register layouts from `ipc4-fw-reg.h`, counter callbacks from platform ops, and IPC/general-message macros.
- Integration role: exported as `ipc4_pcm_ops`, so this is the stream lifecycle implementation used by ALSA PCM callbacks for IPC4 devices.
- Risks and study notes: trigger state accounting is subtle (`started_count`/`paused_count`); ChainDMA diverges from normal pipeline semantics and depends on paired host/link pipelines both marked `use_chain_dma`; delay math intentionally clamps on wrap/invalid large deltas using `DELAY_BOUNDARY`/`DELAY_MAX`; timestamp support is disabled when FW ABI or host counter ops are missing.

## `sources/bpf-next/sound/soc/sof/ipc4-priv.h`
- Purpose: private IPC4 driver declarations shared across implementation files: core state structs, enums, exported ops tables, and helper prototypes.
- Important symbols: `struct sof_ipc4_fw_module`, `sof_ipc4_fw_library`, `sof_ipc4_fw_data`; `enum sof_ipc4_mtrace_type`; extern ops objects `ipc4_loader_ops`, `ipc4_tplg_ops`, `tplg_ipc4_control_ops`, `ipc4_pcm_ops`, `ipc4_mtrace_ops`.
- Dependencies/configuration: pulls in manifest and IPC header types plus `sof-priv.h`; stores platform hooks such as `load_library()` and `intel_configure_mic_privacy()`.
- Integration role: central contract binding loader, topology, PCM, tracing, and control code together around the shared `sdev->private` IPC4 payload.
- Risks and study notes: `fw_lib_xa`, `max_libs_count`, and `pipeline_state_mutex` are the key shared resources to track across files; comments define important invariants like library ID 0 being reserved for base firmware.

## `sources/bpf-next/sound/soc/sof/ipc4-telemetry.c`
- Purpose: exposes IPC4 exception/coredump telemetry slot contents through debugfs as a raw readable buffer.
- Important symbols: `sof_ipc4_query_exception_address()` locates the telemetry debug slot and returns an MMIO address past the separator word; `sof_telemetry_entry_read()` copies out up to `SOF_IPC4_DEBUG_SLOT_SIZE - 4`; `sof_ipc4_create_exception_debugfs_node()` registers the `exception` file.
- Dependencies/configuration: depends on debug slot discovery helper `sof_ipc4_find_debug_slot_offset_by_type()`, MMIO `bar[]` mapping, debugfs, and `snd_sof_dfsentry` bookkeeping.
- Integration role: diagnostic sidecar for postmortem FW exception capture, separate from streaming mtrace logs.
- Risks and study notes: no parsing/validation of coredump payload happens here, only raw export; returns `-EFAULT` if the slot is absent; the “skip first separator magic” convention must stay aligned with `ipc4-telemetry.h`.

## `sources/bpf-next/sound/soc/sof/ipc4-telemetry.h`
- Purpose: defines the IPC4 telemetry/coredump binary format exposed in the exception debug slot.
- Important symbols: target enum `sof_ipc4_coredump_tgt_code`; header IDs `COREDUMP_HDR_ID0/1`, `COREDUMP_ARCH_HDR_ID`; packed structs `sof_ipc4_coredump_hdr`, `sof_ipc4_coredump_arch_hdr`, `sof_ipc4_telemetry_slot_data`.
- Dependencies/configuration: binary ABI header only; packed layout matters for consumers reading raw slot bytes.
- Integration role: shared format description for exception dump producers/consumers; paired directly with `ipc4-telemetry.c`.
- Risks and study notes: this header does not define parser logic, only layout; separator and header-version constants are the first things to verify when decoding captures.

## `sources/bpf-next/sound/soc/sof/ipc4-topology.c`
- Purpose: parses IPC4 topology tokens, maps widgets to FW modules, prepares IPC payloads for module/pipeline creation, configures routes, controls, DAI blobs, resource/CPC accounting, and manifest/NHLT data.
- Important symbols: token tables (`ipc4_token_list`, per-widget token lists); widget setup/prep/free functions for copiers, pipelines, gain, mixer, SRC/ASRC, process modules; `sof_ipc4_widget_setup()` creates module/pipeline instances; `sof_ipc4_route_setup()` binds queues; `sof_ipc4_control_setup()` allocates per-control IPC state.
- Dependencies/configuration: depends on SOF topology token framework, NHLT helpers, firmware module lookup via UUID, CPC lookup from manifest, multiple IDAs (`pipeline_ida`, `alh_group_ida`, per-module `m_ida`), and many IPC4 layout helpers from `ipc4-topology.h`.
- Integration role: this is the IPC4 topology engine behind `ipc4_tplg_ops`; it turns static topology data plus runtime hw_params into concrete FW init/bind messages and prepares the objects later used by PCM/control code.
- Risks and study notes: this file carries most of the policy complexity; format-selection paths assume topology conventions such as paired pin-0 input/output formats; ChainDMA is a major alternative flow with many early exits; queue-id assignment can come from explicit pin bindings or dynamic IDA allocation; `ignore_cpc` module param forces max-frequency behavior by zeroing CPC.

## `sources/bpf-next/sound/soc/sof/ipc4-topology.h`
- Purpose: IPC4 topology/private ABI definitions for module configs, pipeline metadata, copier/gateway payloads, control payloads, and process-module extended pin formats.
- Important symbols: scheduling/resource macros (`SOF_IPC4_FW_PAGE`, `SOF_IPC4_FW_ROUNDUP`, object sizes); node/DAI/ChainDMA constants; structs such as `sof_ipc4_pipeline`, `sof_ipc4_pin_format`, `sof_ipc4_available_audio_format`, `sof_ipc4_copier[_data]`, `sof_ipc4_control_data`, `sof_ipc4_gain`, `sof_ipc4_process`, and control param IDs 200/201/202.
- Dependencies/configuration: depends on public IPC4 headers for base structs/macros; many of these types are serialized directly into FW IPC payloads, so packing and field order are ABI-relevant.
- Integration role: the schema backing topology parsing and module/control setup in `ipc4-topology.c`, `ipc4-control.c`, and PCM/route configuration paths.
- Risks and study notes: comments encode important semantic rules, especially around ChainDMA, ALH multi-gateway addressing, and process-module pin-format extension layout; changes here have broad cross-file impact because most `.c` files reinterpret these payload structs directly.
