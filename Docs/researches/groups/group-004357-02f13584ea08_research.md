## `sources/bpf-next/sound/soc/intel/atom/sst-atom-controls.c`
- Purpose: ASoC control layer for Intel Atom SST DPCM. It translates ALSA kcontrol/DAPM events into SST firmware IPC messages for slot routing, gains, algorithm parameters, SWM mixer topology, media paths, media loops, and SSP configuration.
- Important symbols: `sst_fill_byte_control()` and `sst_fill_and_send_cmd[_unlocked]()` are the generic IPC builders; `sst_send_slot_map()`, `sst_send_algo_cmd()`, `sst_send_gain_cmd()`, `sst_swm_mixer_event()`, `send_ssp_cmd()`, and `sst_dsp_init_v2_dpcm()` are the main outward-facing operations. Static maps `sst_ssp_tx_map`/`sst_ssp_rx_map` cache slot routing in driver memory until widgets are powered.
- Dependencies: Uses `struct sst_data`, global `sst->ops`, DSP message structs/macros from `sst-atom-controls.h` and `sst-mfld-dsp.h`, and ASoC/DAPM/kcontrol APIs. It assumes firmware command IDs, path IDs, and module IDs match the header definitions exactly.
- Integration role: This file is the glue between machine/DAI graph events and DSP runtime configuration. `sst_dsp_init_v2_dpcm()` registers widgets, routes, gain/algo/slot controls, initializes cached gain defaults, and maps controls back onto per-widget `sst_ids` lists for later replay on power-up.
- Risks: Heavy reliance on string matching in `sst_fill_widget_module_info()` makes control-to-widget binding fragile; several helpers require `drv->lock` by convention only; `sst_handle_vb_timer()` uses a function-static `timer_usage`, so usage is shared across all instances; slot-control arrays are 8 entries but enum max is effectively 5 (`none` + 4), leaving unsupported FW slots visible in names/macros.
- Study notes: The core design pattern is “cache in driver, send on DAPM power-on.” Read this file together with the macro-heavy header to understand how names encode pipe/module identity and how lists `algo_list`/`gain_list` drive replay.

## `sources/bpf-next/sound/soc/intel/atom/sst-atom-controls.h`
- Purpose: Header defining SST DSP control ABI and the macro layer used to declare DAPM widgets, controls, route endpoints, path IDs, module IDs, command IDs, and packed IPC payloads.
- Important symbols: `enum sst_path_index`, `enum sst_module_id`, `enum sst_cmd`, `struct sst_dsp_header`, `struct sst_cmd_set_swm`, `struct sst_cmd_set_gain_dual`, `struct sst_cmd_sba_hw_set_ssp`, `struct sst_param_sba_ssp_slot_map`, `struct sst_ids`, `struct sst_gain_mixer_control`, `struct sst_algo_control`, `struct sst_enum`.
- Configuration/macros: `SST_FILL_DESTINATION*` and `SST_FILL_DEFAULT_DESTINATION()` encode DSP destination fields; `SST_PATH_*`, `SST_SWM_MIXER`, `SST_GAIN_KCONTROLS`, `SST_ALGO_KCONTROL_*`, and `SST_SSP_SLOT_CTL` generate static ASoC control/widget descriptors with compound-literal private state.
- Dependencies: Includes ASoC/TLV headers and depends on external `struct sst_pcm_format` and machine-specific constants from included platform headers. The packed structs are ABI-sensitive and are consumed directly by `sst-atom-controls.c`.
- Integration role: Serves as both protocol description and declarative DSL for the platform driver. Most runtime objects in `sst-atom-controls.c` are instances of these structs created through the macros here.
- Risks: Many object instances live as addresses of compound literals in static initializers; safe in this context, but awkward to reason about. Several enums expose values not used by the visible code (`VOIP`, `BT`, probe paths), so visible routing is a subset of the ABI surface.
- Study notes: This header is the key to decoding control names and firmware message layout. The path/module constants explain why control names embed pipe names and why `pipe_id | instance_id` is used in gain sends.

## `sources/bpf-next/sound/soc/intel/atom/sst-mfld-dsp.h`
- Purpose: Firmware/DSP interface header for Merrifield/Baytrail-class SST devices. It defines IPC IDs, mailbox sizes, stream parameter structs, firmware reply structs, timestamp layouts, and generic byte-stream container `snd_sst_bytes_v2`.
- Important symbols: `SST_MAX_BIN_BYTES`, mailbox offsets, IPC command IDs like `IPC_IA_ALLOC_STREAM_MRFLD`, `IPC_IA_START_STREAM_MRFLD`, `IPC_IA_DRAIN_STREAM_MRFLD`; stream/config structs `snd_sst_params`, `snd_sst_alloc_mrfld`, `snd_sst_tstamp`, and IPC headers `ipc_header_mrfld`, `ipc_dsp_hdr`.
- Dependencies: Used by both the platform-facing SST wrapper (`sst-mfld-platform*`) and the core SST transport/firmware code. Struct packing and bitfields are critical because these layouts are written directly to device memory or mailbox regions.
- Integration role: Defines the on-wire/on-mailbox ABI used by PCM/compress allocation, control byte streams, timestamps, firmware init replies, and stream lifecycle IPC.
- Risks: Bitfields in packed structs are compiler/endianness sensitive; correctness depends on kernel conventions and platform expectations. Several constants overlap semantically across old/new IPC styles, so readers need to track which code path uses which header flavor.
- Study notes: For stream allocation and control flow, the key structs are `snd_sst_params`, `snd_sst_alloc_mrfld`, `snd_sst_tstamp`, and `snd_sst_bytes_v2`. Keep this header nearby when reading `sst_stream.c`, `sst_drv_interface.c`, and `sst-atom-controls.c`.

## `sources/bpf-next/sound/soc/intel/atom/sst-mfld-platform-compress.c`
- Purpose: ALSA compressed-audio frontend for SST. It maps `snd_compress_ops` callbacks to `compress_sst_ops` provided by the SST core device.
- Important symbols: `sst_platform_compr_open/free/set_params/trigger/pointer/ack/get_caps/get_codec_caps/set_metadata`, and callback trampolines `sst_compr_fragment_elapsed()` / `sst_drain_notify()`.
- Dependencies: Uses global `sst`, `struct sst_runtime_stream`, `struct snd_sst_params`, and helper `sst_fill_stream_params()` from the PCM/platform layer. Codec parameter filling is limited to MP3 and AAC in visible code.
- Integration role: Allocates per-stream runtime state, powers the DSP, constructs firmware stream params, forwards lifecycle operations to `sst->compr_ops`, and exposes timestamps/caps to ALSA compress userspace.
- Risks: `sst_platform_compr_free()` ignores `ret_val` and always returns `0`; unsupported codec formats are rejected early; `pointer()` uses `do_div()` on a copy of `copied_total`, which is fine but a detail easy to misread. Open path powers DSP before full stream allocation.
- Study notes: This is thin glue; most real work is in `sst_drv_interface.c` and `sst_stream.c`. The callback registration in `set_params()` is the link that lets DSP async events drive `snd_compr_fragment_elapsed()` and drain notification.

## `sources/bpf-next/sound/soc/intel/atom/sst-mfld-platform-pcm.c`
- Purpose: Main ASoC platform driver for PCM, compressed playback, backend SSP DAIs, and DSP registration handoff.
- Important symbols: Global `struct sst_device *sst`, registration helpers `sst_register_dsp()` / `sst_unregister_dsp()`, stream setup helpers `sst_fill_stream_params()`, DAI ops tables, `sst_soc_platform_drv`, and suspend/resume hooks `sst_soc_prepare()` / `sst_soc_complete()`.
- Configuration: `dpcm_strm_map[]` hardwires FE device/stream direction to firmware `device_id`/`task_id`. `sst_platform_pcm_hw` constrains PCM buffers and features; DAI array declares FE and BE endpoints like `media-cpu-dai`, `compress-cpu-dai`, `ssp0-port`, `ssp2-port`.
- Dependencies: Calls into `sst-atom-controls.c` for DSP graph/control init and gain muting, and into `sst_drv_interface.c`/`sst_stream.c` through `sst->ops`. Depends on `struct sst_platform_data` from platform probe.
- Integration role: Owns ALSA-facing PCM/compress/DAI registration and the global DSP pointer shared with the SST core. It bridges FE prepare/trigger/pointer logic and BE SSP programming.
- Risks: Global `sst` means a single registered DSP instance for the whole platform driver; `sst_media_open()` unlock path is subtle but correct only because `goto out_ops` handles the locked case; power-down happens before stream close in close/free paths; stream mapping ignores `sdev` argument in visible `sst_get_stream_mapping()`.
- Study notes: Read this as the top-level orchestrator for the Atom SST stack. FE audio uses `sst_media_*`, compress uses `sst_platform_compress_ops`, and BE links rely on control-layer SSP/message helpers.

## `sources/bpf-next/sound/soc/intel/atom/sst-mfld-platform.h`
- Purpose: Shared public header between the platform driver and the SST core wrapper layer.
- Important symbols: `struct pcm_stream_info`, `enum sst_drv_status`, `struct sst_compress_cb`, callback vtables `struct compress_sst_ops` and `struct sst_ops`, runtime wrapper `struct sst_runtime_stream`, device wrapper `struct sst_device`, and per-platform state `struct sst_data`.
- Configuration: Buffer sizing limits (`SST_MAX_BUFFER`, period bounds) and driver name `DRV_NAME`.
- Dependencies: Includes the DSP ABI header and control header, so it sits at the boundary between low-level firmware transport and ASoC platform code.
- Integration role: Defines the abstract operation surface that the SST core exports to the ALSA platform side. `sst_device` registration binds those ops to the global `sst` pointer used in platform/control files.
- Risks: The wrapper is intentionally thin; error handling and ownership largely live in callers. `struct sst_data` stores the reusable SSP command object and byte-stream buffer, so synchronization around `lock` matters.
- Study notes: This header is the contract between `sst_drv_interface.c` and the PCM/compress/control code. If tracing a call path, this is where function-pointer direction becomes clear.

## `sources/bpf-next/sound/soc/intel/atom/sst/Makefile`
- Purpose: Build wiring for the legacy Intel SST core and enumeration frontends.
- Important symbols/config: `snd-intel-sst-core-y := sst.o sst_ipc.o sst_stream.o sst_drv_interface.o sst_loader.o sst_pvt.o`; optional `sst_pci.o` and `sst_acpi.o`.
- Dependencies: Controlled by `CONFIG_SND_SST_ATOM_HIFI2_PLATFORM`, `..._PCI`, and `..._ACPI`.
- Integration role: Shows the core object split: transport/control (`sst_ipc.o`, `sst_pvt.o`), stream lifecycle (`sst_stream.o`), ALSA-facing wrapper (`sst_drv_interface.o`), and firmware loading (`sst_loader.o`).
- Risks: None in code, but build-time selection matters: core object can exist without a particular enumeration frontend.
- Study notes: Useful roadmap for reading order; the object list mirrors the runtime layering well.

## `sources/bpf-next/sound/soc/intel/atom/sst/sst.c`
- Purpose: Core SST driver context setup, IRQ dispatch, workqueue init, runtime/system PM hooks, and firmware version sysfs exposure.
- Important symbols: `intel_sst_interrupt_mrfld()`, `intel_sst_irq_thread_mrfld()`, `sst_driver_ops()`, `sst_context_init()`, `sst_context_cleanup()`, `intel_sst_runtime_suspend()`, `intel_sst_suspend()`, `intel_sst_resume()`, and `mrfld_ops`.
- Dependencies: Uses low-level helpers from `sst_pvt.c`, IPC helpers from `sst_ipc.c`, loader ops from `sst_loader.c`, and stream reallocation from `sst_stream.c`. Platform-specific capability selection is via `dev_id`.
- Integration role: Owns the lifetime of `struct intel_sst_drv`, installs threaded IRQ handling, requests firmware asynchronously, and coordinates suspend/resume state with stream preservation or reallocation.
- Risks: Suspend/resume is stateful and assumes no running streams at system suspend; runtime suspend and system suspend both move firmware toward reset; many operations rely on `ctx->ops` being platform-correct. `sst_context_init()` requests threaded IRQ before firmware is loaded, which is intentional but increases ordering sensitivity.
- Study notes: The split between top-half IRQ (`busy`/`done` bit handling) and threaded processing is central. The PM code also shows how “streams_lost_on_suspend” changes behavior for Baytrail-class platforms.

## `sources/bpf-next/sound/soc/intel/atom/sst/sst.h`
- Purpose: Private internal header for the SST core driver.
- Important symbols: firmware/driver state enums (`SST_FW_LOADING`, `SST_RESET`, stream states), internal transport structs `sst_block`, `stream_info`, firmware image structs `sst_fw_header`/`fw_module_header`/`fw_block_info`, main driver context `struct intel_sst_drv`, and ops table `struct intel_sst_ops`.
- Dependencies: Included throughout `sound/soc/intel/atom/sst/*`. It ties together platform info from `asm/platform_sst_audio.h` with internal queues, locks, firmware buffers, and IPC state.
- Integration role: Describes the SST core’s internal object model: one driver context, per-stream state array, async block wait list, IPC dispatch list, firmware cache, and platform-specific ops.
- Risks: Very large shared state surface; many members are mutated across IRQ, workqueue, PM, and ALSA paths, so lock discipline is critical. Several helpers exported here return raw firmware-style results that callers must normalize.
- Study notes: This is the best reference for understanding which fields are authoritative for stream state, firmware state, mailbox locations, and suspend/resume bookkeeping.

## `sources/bpf-next/sound/soc/intel/atom/sst/sst_acpi.c`
- Purpose: ACPI enumeration frontend for SST/LPE devices on Baytrail/Cherrytrail-class systems. It selects machine data, maps resources, creates platform/machine devices, and initializes the SST core.
- Important symbols: static platform descriptors `byt_fwparse_info`, `byt_ipc_info`, `byt_*_res_info`, `byt_rvp_platform_data`, `chv_platform_data`; functions `sst_platform_get_resources()`, `sst_acpi_probe()`, `sst_acpi_remove()`.
- Dependencies: Relies on ACPI match tables, Intel DSP driver selection helpers, SoC/machine match tables, `sst_alloc_drv_context()`, `sst_context_init()`, and the external platform driver name `"sst-mfld-platform"`.
- Integration role: Converts ACPI-discovered resources into a populated `intel_sst_drv`, then instantiates the ASoC platform side and machine driver side as separate platform devices.
- Risks: Resource mapping is platform-quirk-heavy; special-case `"LPE0F28"` mutates the resource range in-place to emulate an expected monolithic LPE base; probe error paths after creating child platform devices do not visibly unregister them here.
- Study notes: This file explains how the legacy SST core gets paired with the atom platform driver in ACPI systems. The resource descriptor tables are the main hardware-specific content.

## `sources/bpf-next/sound/soc/intel/atom/sst/sst_drv_interface.c`
- Purpose: Adapter layer exposing SST core operations as `sst_ops` and `compress_sst_ops` used by the ALSA platform driver.
- Important symbols: `sst_power_control()`, PCM/compress open/close/start/pause/resume/timestamp helpers, `sst_send_byte_stream()`, static ops tables `pcm_ops` and `compr_ops`, and registration bridge `sst_register()` / `sst_unregister()`.
- Dependencies: Calls into core helpers such as `sst_get_stream()`, `sst_prepare_and_post_msg()`, `sst_pause_stream()`, `sst_send_byte_stream_mrfld()`, and PM runtime. Depends on mailbox timestamp layout from `sst-mfld-dsp.h`.
- Integration role: Converts generic ALSA/runtime concepts into the internal SST core API expected by `sst-mfld-platform*.c`. This is where `struct sst_device` gets populated and registered globally.
- Risks: Several functions treat firmware-not-running as no-op success (`sst_stream_start/drop/pause/resume/init`), which hides failures during reset/recovery windows; `sst_cdev_ack()` writes `bytes_copied` directly into mailbox state; compress codec caps are hardcoded and minimal.
- Study notes: This file is the narrow waist of the legacy stack. If the platform driver calls `sst->ops`, it lands here first before entering the deeper IPC/stream logic.

## `sources/bpf-next/sound/soc/intel/atom/sst/sst_ipc.c`
- Purpose: IPC queueing, block/wait management, interrupt acknowledgement, and reply/async-message decoding for the Merrifield-style SST mailbox protocol.
- Important symbols: `sst_create_block()`, `sst_wake_up_block()`, `sst_post_message_mrfld()`, `intel_sst_clear_intr_mrfld()`, `sst_process_reply_mrfld()`, and async handler `process_fw_async_msg()`.
- Dependencies: Uses internal queue/list primitives from `struct intel_sst_drv`, low-level shim accessors from `sst_pvt.c`, and message/header definitions from `sst-mfld-dsp.h`.
- Integration role: Sits between the IRQ thread and waiting callers. It serializes outgoing IPC onto hardware registers and turns incoming mailbox traffic into either wakeups for blocked callers or callbacks/notifications for streams and firmware-init handling.
- Risks: Sync post does a bounded busy-wait loop on the IPC busy bit; async handler trusts mailbox payload structure based on `cmd_id`; large-message response data is heap-copied and ownership is delicate. Logging of firmware async errors hex-dumps the same buffer repeatedly inside a loop.
- Study notes: Understand the two identifiers in play: IPC `msg_id` and per-call `drv_id`/private ID. `sst_wake_up_block()` matches on both, which is how synchronous command/reply pairing works.

## `sources/bpf-next/sound/soc/intel/atom/sst/sst_loader.c`
- Purpose: Firmware acquisition, validation, parsing, memory copy scheduling, and DSP reset/start sequencing for SST firmware boot.
- Important symbols: `intel_sst_reset_dsp_mrfld()`, `sst_start_mrfld()`, `sst_validate_fw_image()`, `sst_parse_fw_memcpy()`, `sst_do_memcpy()`, `sst_firmware_load_cb()`, `sst_request_fw()`, `sst_load_fw()`.
- Dependencies: Uses firmware image structs from `sst.h`, memory-copy list nodes, PM QoS, and platform-specific post-download hook `sst_post_download_mrfld()`.
- Integration role: Transforms firmware blobs into a list of IRAM/DRAM/DDR copy operations, writes them into device memory, writes DCCM configuration, starts the DSP, and waits for firmware init completion via the IPC block mechanism.
- Risks: `sst_load_fw()` unconditionally sets `sst_state = SST_FW_RUNNING` at the end even if `ret_val` is nonzero; parsing trusts firmware-internal module/block counts after header validation; async firmware callback drops the image if state is no longer `SST_RESET` or cache already exists.
- Study notes: The firmware format here is custom, not ELF in the visible Baytrail path. The memcpy list abstraction keeps parsing separate from actual transfer and is also used for cleanup bookkeeping.

## `sources/bpf-next/sound/soc/intel/atom/sst/sst_pci.c`
- Purpose: PCI enumeration frontend for SST devices.
- Important symbols: `sst_platform_get_resources()`, `intel_sst_probe()`, `intel_sst_remove()`, PCI ID table `intel_sst_ids`, and driver `sst_driver`.
- Dependencies: Uses `pci->dev.platform_data` for platform info, `sst_alloc_drv_context()`, `sst_context_init()`, `sst_configure_runtime_pm()`, and `relocate_imr_addr_mrfld()` for DDR base validation.
- Integration role: PCI counterpart to `sst_acpi.c`; it maps PCI BARs for DDR/SHIM/SRAM/IRAM/DRAM, initializes the SST core, and registers PM support.
- Risks: Probe ordering is slightly odd: `sst_context_init()` is called before `pcim_enable_device()` and BAR mapping in visible code, so `context_init` must not depend on mapped resources yet. Only Tangier (`PCI_DEVICE_ID_INTEL_SST_TNG`) is matched here.
- Study notes: Compared with ACPI, PCI path is simpler and depends on platform data supplied externally. Resource validation against firmware library base is a notable hardware sanity check.

## `sources/bpf-next/sound/soc/intel/atom/sst/sst_pvt.c`
- Purpose: Miscellaneous low-level helpers for register I/O, state changes, blocking waits, IPC message construction, private-ID allocation, and dispatch-list posting.
- Important symbols: `sst_shim_read/write[64]()`, `sst_wait_timeout()`, `sst_create_ipc_msg()`, `sst_prepare_and_post_msg()`, `sst_assign_pvt_id()`, `get_stream_info()`, `get_stream_id_mrfld()`, `relocate_imr_addr_mrfld()`.
- Dependencies: Used pervasively by the rest of the SST core. It depends on the central `intel_sst_drv` data model and wait queue.
- Integration role: Provides the common mechanics that higher-level code builds on: all structured IPC send paths eventually funnel through `sst_prepare_and_post_msg()`.
- Risks: `sst_wait_timeout()` returns `-block->ret_code`, so callers must know firmware return-code polarity; on timeout it writes `sst_state = SST_RESET` without taking `sst_lock` through `sst_set_fw_state_locked()`. Private-ID space is only 15 blocks wide.
- Study notes: This file is small but foundational. `sst_prepare_and_post_msg()` is the most important function to trace because it bundles header creation, dispatch, optional response wait, and response payload duplication.

## `sources/bpf-next/sound/soc/intel/atom/sst/sst_stream.c`
- Purpose: Stream lifecycle implementation for PCM/compress streams: allocation, start, pause/resume, drain, drop, free, and byte-stream command transport.
- Important symbols: `sst_alloc_stream_mrfld()`, `sst_realloc_stream()`, `sst_start_stream()`, `sst_send_byte_stream_mrfld()`, `sst_pause_stream()`, `sst_resume_stream()`, `sst_drop_stream()`, `sst_drain_stream()`, `sst_free_stream()`.
- Dependencies: Uses stream descriptors from `sst.h`, stream/config ABI from `sst-mfld-dsp.h`, and generic IPC sender `sst_prepare_and_post_msg()`.
- Integration role: Owns the mapping from ALSA/platform stream metadata to firmware stream allocation and control IPC. It is also where mailbox timestamp address (`alloc_param.ts`) is computed.
- Risks: `sst_send_byte_stream_mrfld()` copies from `&bytes->bytes` rather than `bytes->bytes`; same address in practice for a flexible array but stylistically brittle. State machine is manual and spread across `status`, `prev`, `resume_status`, `resume_prev`; wrong sequencing can produce `-EBADRQC`.
- Study notes: Resume handling is worth extra attention: recreated paused streams may be auto-started or left idle depending on `resume_prev`. This file contains most firmware-facing stream state policy.

## `sources/bpf-next/sound/soc/intel/avs/Makefile`
- Purpose: Build wiring for the newer Intel AVS driver stack.
- Important symbols/config: Core object list `snd-soc-avs-y := dsp.o ipc.o messages.o utils.o core.o loader.o topology.o path.o pcm.o board_selection.o control.o sysfs.o`, plus platform files (`skl.o`, `apl.o`, `cnl.o`, `icl.o`, `tgl.o`, `mtl.o`, `lnl.o`, `ptl.o`), optional debugfs/probes, and `boards/`.
- Dependencies: Guarded by `CONFIG_SND_SOC_INTEL_AVS`; extra debug objects require `CONFIG_DEBUG_FS`.
- Integration role: Shows AVS is a separate, more modern driver family living alongside legacy SST, not part of the same object graph.
- Risks: None in source terms, but this split matters when comparing legacy Atom SST with AVS paths.
- Study notes: Useful contrast point: AVS is organized around common core + per-platform DSP ops, similar in concept but broader and newer than the SST stack.

## `sources/bpf-next/sound/soc/intel/avs/apl.c`
- Purpose: Apollo Lake-specific AVS DSP operations implementation: interrupt handling, firmware log control/drain, coredump gathering, and D0ix policy.
- Important symbols: `avs_apl_dsp_interrupt()`, `avs_apl_enable_logs()`, `avs_apl_log_buffer_status()`, `avs_apl_coredump()`, `avs_apl_d0ix_toggle()`, `avs_apl_set_d0ix()`, and exported ops table `avs_apl_dsp_ops`.
- Dependencies: Uses common AVS infrastructure from `avs.h`, IPC helpers like `avs_ipc_set_enable_logs()`/`avs_ipc_set_d0ix()`, log-buffer helpers, topology/path structures, and HDA register access.
- Integration role: Supplies the `struct avs_dsp_ops` implementation for the APL platform, plugging into the generic AVS core via function pointers.
- Risks: D0ix decision scans all active paths/modules under `path_list_lock`; any copier gateway without LP buffers blocks low-power transition. Coredump logic depends on log buffer content ordering and uses polling waits with short timeout.
- Study notes: This file is a good modern counterpart to legacy SST platform-specific ops: much less custom mailbox handling, more structured platform callbacks.

## `sources/bpf-next/sound/soc/intel/avs/avs.h`
- Purpose: Core private header for the AVS driver family.
- Important symbols: `struct avs_dsp_ops`, `struct avs_spec`, `struct avs_dev`, `struct avs_ipc_msg`, `struct avs_ipc`, helper macro `avs_dsp_op()`, and a large set of prototypes for DSP control, IPC, firmware loading, topology/module management, and component registration.
- Dependencies: Includes HDA, firmware, device, and AVS internal protocol/register headers. This is the central type contract for all AVS source files.
- Integration role: Defines the AVS architecture: one `avs_dev` wraps HDA bus state, firmware/runtime metadata, IPC state, topology/path/component lists, and platform-specific `avs_spec` with `avs_dsp_ops`.
- Risks: Large shared state with mixed mutex/spinlock/completion domains; D0ix and recovery fields indicate substantial concurrency complexity. Error-normalization macro `AVS_IPC_RET()` must be applied correctly by callers.
- Study notes: Compared with SST, AVS is more explicitly layered: platform spec + common IPC object + module/pipeline/resource managers. `avs_dsp_ops` is the key abstraction boundary.
