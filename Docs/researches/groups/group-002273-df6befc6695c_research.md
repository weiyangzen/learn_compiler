## `sources/bpf-next/drivers/media/v4l2-core/v4l2-jpeg.c`
Purpose: shared V4L2 JPEG helper library for parsing JPEG headers and exporting default JPEG tables used by drivers/users of `media/v4l2-jpeg.h`.

Important symbols/configuration:
- Marker constants (`SOF0`, `DHT`, `DQT`, `DRI`, `APP14`, `SOS`, etc.) encode JPEG syntax.
- Exported reference data: `v4l2_jpeg_ref_table_*`, `v4l2_jpeg_zigzag_scan_index`; these are ABI-like shared constants for JPEG quantization/Huffman defaults.
- Core parser entrypoint: `v4l2_jpeg_parse_header(void *buf, size_t len, struct v4l2_jpeg_header *out)`.
- Internal stream helpers: `jpeg_get_byte`, `jpeg_get_word_be`, `jpeg_skip`, `jpeg_next_marker`, `jpeg_reference_segment`.
- Header parsers: `jpeg_parse_frame_header`, `jpeg_parse_scan_header`, `jpeg_parse_quantization_tables`, `jpeg_parse_huffman_tables`, `jpeg_parse_restart_interval`, `jpeg_parse_app14_data`.

Dependencies/integration:
- Depends on kernel unaligned access helpers and V4L2 JPEG structs/enums from `media/v4l2-jpeg.h`.
- Designed for media drivers that need marker offsets, parsed frame/scan metadata, quant/Huffman table references, restart interval, and Adobe APP14 transform.
- Stops parsing at `SOS` and returns `ecs_offset`, leaving entropy-coded data untouched.

Risks:
- `DHT`/`DQT` segment references are stored into `out->dht[out->num_dht++ % 4]` / `out->dqt[...]`; more than 4 such segments silently wrap the saved references even though counts continue.
- Quantization parsing depends on `out->frame.precision`; if `DQT` appears before `SOF`, precision may still be default/zero in caller-provided storage.
- Strict baseline/extended support only; many legal JPEG variants are rejected (`SOF2+`, arithmetic coding, unusual sampling, >4 components).

Study notes:
- Good file to understand how V4L2 normalizes bitstream metadata into reusable driver-facing structs.
- The parser is intentionally shallow: validates marker layout and captures references, not full entropy decoding.

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-mc.c`
Purpose: V4L2 media-controller glue for building simple media graphs, creating firmware-node links, and managing pipeline power/use counts.

Important symbols/configuration:
- `v4l2_mc_create_media_graph()` auto-wires common analog/webcam topologies by `media_entity.function`.
- Source control helpers: `v4l_enable_media_source`, `v4l_disable_media_source`, `v4l_vb2q_enable_media_source`.
- Firmware graph helpers: `v4l2_create_fwnode_links_to_pad`, `v4l2_create_fwnode_links`.
- Pipeline PM core: `pipeline_pm_use_count`, `pipeline_pm_power_one`, `pipeline_pm_power`, `v4l2_pipeline_pm_get/put`, `v4l2_pipeline_link_notify`.

Dependencies/integration:
- Relies on media-controller core (`media_device`, `media_entity`, `media_graph`, pad/link APIs), V4L2 subdev/video entity classification helpers, and vb2 queue ownership.
- `v4l2_mc_create_media_graph()` is for legacy/simple hardware models; it links tuners, IF blocks, decoders, I/O nodes, and connectors.
- Pipeline PM uses `v4l2_subdev_call(subdev, core, s_power, ...)` on subdevices based on graph traversal.

Risks:
- Auto-graph creation is heuristic and function-code driven; it is unsuitable for complex MC-centric devices and can misrepresent hardware if entity functions/pads are inconsistent.
- PM rollback is partial/manual; failures during `pipeline_pm_power()` require careful reasoning about already-updated entities.
- `v4l_enable_media_source()` converts any source-enable callback failure to `-EBUSY`, losing more specific error detail.

Study notes:
- This file is the bridge between abstract media topology and runtime power/source arbitration.
- Pay attention to pad discovery via `media_get_pad_index(..., PAD_SIGNAL_*)`; entity pad metadata accuracy is critical.

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-mem2mem.c`
Purpose: core mem2mem framework for V4L2/vb2 devices, covering job scheduling, queue helpers, stream lifecycle, request integration, and optional media-controller registration.

Important symbols/configuration:
- State bits: `TRANS_QUEUED`, `TRANS_RUNNING`, `TRANS_ABORT`, `QUEUE_PAUSED`.
- Queue offset discriminator: `DST_QUEUE_OFF_BASE` for CAPTURE mmap offsets.
- Device/context structs: `struct v4l2_m2m_dev`, queue-context access via `get_queue_ctx()`.
- Ready-queue helpers: `v4l2_m2m_next_buf`, `v4l2_m2m_last_buf`, `v4l2_m2m_buf_remove*`, `v4l2_m2m_buf_queue`.
- Scheduler: `__v4l2_m2m_try_queue`, `v4l2_m2m_try_run`, `v4l2_m2m_try_schedule`, `v4l2_m2m_job_finish`, `v4l2_m2m_buf_done_and_job_finish`, `v4l2_m2m_cancel_job`.
- Buffer/ioctl/file-op helpers: `v4l2_m2m_reqbufs/querybuf/qbuf/dqbuf/prepare_buf/create_bufs/expbuf/streamon/streamoff/poll/mmap`.
- Drain/LAST-buffer helpers: `v4l2_update_last_buf_state`, `v4l2_m2m_last_buffer_done`, stop/start-streaming state updates.
- MC registration under `CONFIG_MEDIA_CONTROLLER`: `v4l2_m2m_register_media_controller`, `..._unregister_media_controller`.

Dependencies/integration:
- Heavy integration with vb2 (`vb2_queue`, `vb2_*` ioctls, done queues, request objects), V4L2 fh/dev/event layers, media-controller entities/interfaces, and driver callbacks in `struct v4l2_m2m_ops`.
- Driver must provide `device_run`; may also provide `job_ready`, `job_abort`, and queue init callback for `v4l2_m2m_ctx_init()`.
- Supports request API ordering guarantees and special held-capture-buffer flow via `VB2_V4L2_FL_SUPPORTS_M2M_HOLD_CAPTURE_BUF`.

Risks:
- Concurrency is subtle: scheduling and cancellation cross spinlocks, wait queues, workqueues, and driver callbacks.
- `v4l2_m2m_buf_remove_by_buf()` assumes the buffer is in `rdy_queue`; misuse would corrupt list state.
- `v4l2_m2m_register_media_controller()` has dead code `return 0;` after `return ret;`, suggesting cleanup/maintenance debt.
- Hold-capture-buffer semantics and drain state transitions are easy to get wrong in drivers.

Study notes:
- This file is the kernel-side scheduler contract for codec/scaler mem2mem drivers.
- Follow the lifecycle: queue buffer -> ready queue -> job queue -> `device_run` -> buffer done/job finish.
- The CAPTURE mmap offset rebasing is important ABI behavior for userspace.

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-spi.c`
Purpose: helper routines to bind V4L2 subdevices to SPI devices.

Important symbols/configuration:
- `v4l2_spi_subdev_init()` initializes `struct v4l2_subdev` from `struct spi_device`, sets `V4L2_SUBDEV_FL_IS_SPI`, owner/dev pointers, cross-links drvdata, and names the subdev.
- `v4l2_spi_subdev_unregister()` unregisters dynamically-created SPI devices only when they are not firmware-described (`!of_node && !fwnode`).
- `v4l2_spi_new_subdev()` creates an SPI child from `spi_board_info`, optionally loads module by `modalias`, grabs module ref, retrieves the subdev from SPI drvdata, and registers it with a `v4l2_device`.

Dependencies/integration:
- Depends on SPI core device creation and V4L2 device/subdev registration internals (`__v4l2_device_register_subdev`).
- Intended for board-info style or dynamically instantiated SPI-attached sensors/bridges.

Risks:
- Assumes the SPI driver's probe has already set `spi_set_drvdata(spi, sd)` before `v4l2_spi_new_subdev()` reads it.
- Cleanup paths depend on correct module refcount symmetry and unregistering the SPI device if subdev registration fails.

Study notes:
- This is small but important legacy glue between bus enumeration and V4L2 subdev registration.

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-subdev-priv.h`
Purpose: private header exposing privacy-LED helpers for internal subdev code.

Important symbols/configuration:
- Declares `v4l2_subdev_get_privacy_led()` and `v4l2_subdev_put_privacy_led()`.

Dependencies/integration:
- Included by `v4l2-subdev.c`; not a public UAPI or general external header in this subset.

Risks:
- Comment typo (`pivate`) only; otherwise minimal surface.

Study notes:
- Signals that privacy LED management is intentionally internalized behind narrow helpers.

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-subdev.c`
Purpose: main V4L2 subdevice implementation: file operations, ioctl dispatch, state allocation, pad/format validation wrappers, link validation, routing/streams API helpers, privacy LED control, and stateful stream management.

Important symbols/configuration:
- `struct v4l2_subdev_stream_config` stores per-pad/per-stream format/crop/compose/interval plus enabled state.
- Experimental streams API gate: static `v4l2_subdev_enable_streams_api` under `CONFIG_VIDEO_V4L2_SUBDEV_API`.
- File ops: `v4l2_subdev_fops`, with `subdev_open`, `subdev_close`, `subdev_ioctl`, `subdev_poll`.
- Wrapper tables: `v4l2_subdev_call_wrappers` and internal `call_*` validators for pad/video ops.
- IOCTL engine: `subdev_do_ioctl()`, including control ioctls, event ioctls, subdev pad-format/crop/selection/timings/routing/client-cap ioctls.
- State management: `__v4l2_subdev_state_alloc/free`, `__v4l2_subdev_init_finalize`, `v4l2_subdev_cleanup`, `__v4l2_subdev_state_get_*`.
- MC helpers: `v4l2_subdev_link_validate`, `v4l2_subdev_link_validate_default`, `v4l2_subdev_get_fwnode_pad_1_to_1`, `v4l2_subdev_has_pad_interdep`.
- Streams/routing helpers: `v4l2_subdev_set_routing*`, `v4l2_subdev_routing_validate`, `v4l2_subdev_enable_streams`, `v4l2_subdev_disable_streams`, `v4l2_subdev_s_stream_helper`, frame-desc passthrough helpers.
- Privacy LED helpers: `v4l2_subdev_get_privacy_led`, `v4l2_subdev_put_privacy_led`, plus automatic on/off in streaming paths.

Dependencies/integration:
- Central dependency hub for media-controller, V4L2 control/event/ioctl layers, LED class, fwnode graph, and driver-provided `struct v4l2_subdev_ops/internal_ops`.
- Supports both legacy single-stream and newer routed multi-stream subdevices.
- Uses subdev active state locking heavily; callers may pass explicit state or rely on wrapper lock acquisition.

Risks:
- Behavior is heavily compile-time gated (`CONFIG_VIDEO_V4L2_SUBDEV_API`, `CONFIG_MEDIA_CONTROLLER`, `CONFIG_COMPAT`, `CONFIG_LEDS_CLASS`), so runtime surface changes materially by config.
- Streams API remains explicitly experimental here; capability bits are masked unless the static toggle is enabled.
- Many ioctl branches silently force `stream = 0` when client lacks stream capability, which matters for mixed old/new userspace.
- `v4l2_subdev_is_streaming()` calls `v4l2_subdev_get_locked_active_state()` and iterates without an obvious unlock in this file; worth reviewing in the broader implementation contract.
- Link validation tolerates some driver bugs for compatibility, e.g. missing video-device `.link_validate()` only warns once.

Study notes:
- This is the core file for understanding modern V4L2 subdev semantics.
- Separate mental models are needed for:
  - ioctl-facing TRY vs ACTIVE state,
  - legacy `.s_stream()` vs stream-mask enable/disable,
  - per-pad legacy config arrays vs routed `stream_configs`.

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-trace.c`
Purpose: instantiates and exports V4L2/vb2 tracepoints.

Important symbols/configuration:
- `CREATE_TRACE_POINTS` with `<trace/events/v4l2.h>`.
- Exports `vb2_v4l2_buf_done`, `vb2_v4l2_buf_queue`, `vb2_v4l2_dqbuf`, `vb2_v4l2_qbuf`.

Dependencies/integration:
- Depends on tracepoint definitions in `trace/events/v4l2.h`.
- Makes these tracepoints available to GPL modules and tracing infrastructure.

Risks:
- No logic here; integration risk is mainly keeping symbol/export names aligned with trace definitions.

Study notes:
- This file is pure trace plumbing, not behavior.

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-vp9.c`
Purpose: VP9 helper library for V4L2 stateless/stateful decoder support, exporting default probability tables and implementing probability/frame-context update/adaptation routines from the VP9 spec.

Important symbols/configuration:
- Large exported constant tables: `v4l2_vp9_kf_y_mode_prob`, `v4l2_vp9_kf_partition_probs`, `v4l2_vp9_kf_uv_mode_prob`, `v4l2_vp9_default_probs`.
- Probability update pipeline: `update_prob`, `update_tx_probs`, `update_coef_probs`, `update_skip_probs`, `update_inter_mode_probs`, `update_interp_filter_probs`, `update_is_inter_probs`, `update_frame_reference_mode_probs`, `update_y_mode_probs`, `update_partition_probs`, `update_mv_probs`.
- Public state update APIs: `v4l2_vp9_fw_update_probs`, `v4l2_vp9_reset_frame_ctx`, `v4l2_vp9_adapt_coef_probs`, `v4l2_vp9_adapt_noncoef_probs`, `v4l2_vp9_seg_feat_enabled`.
- Math helpers: `fastdiv`, `inv_recenter_nonneg`, `merge_prob`, variant-specific merge/adapt helpers.

Dependencies/integration:
- Depends on `media/v4l2-vp9.h` structures such as `v4l2_ctrl_vp9_frame`, `v4l2_ctrl_vp9_compressed_hdr`, `v4l2_vp9_frame_context`, and symbol-count structs.
- This is codec-domain logic for drivers/userspace interfaces that already parsed compressed headers and symbol counts.

Risks:
- Spec mapping is manual and dense; correctness depends on keeping these helper transforms aligned with VP9 sections cited in comments.
- `update_mv_prob()` returns `delta` instead of combining with previous probability when nonzero; this is deliberate per current interpretation here, but it is a hotspot for spec/regression review.
- `fastdiv()` only supports divisors up to 256 via lookup table; larger values hit `WARN_ON` and fall back to returning `dividend`.

Study notes:
- The comments map helpers directly to VP9 spec sections; treat them as a guide for correlating kernel implementation to normative behavior.
- This file is mostly algorithm/data, not device I/O.

## `sources/bpf-next/drivers/memory/Kconfig`
Purpose: Kconfig menu for memory-controller and memory-bus related drivers.

Important symbols/configuration:
- Top-level `menuconfig MEMORY`.
- Core hidden symbol `DDR`, selected by DDR-controller users such as `TI_EMIF`.
- Driver options include `ARM_PL172_MPMC`, `ATMEL_EBI`, `BRCMSTB_DPFE`, `BRCMSTB_MEMC`, `TI_AEMIF`, `TI_EMIF`, `OMAP_GPMC`, `TI_EMIF_SRAM`, `FPGA_DFL_EMIF`, `STM32_OMM`, etc.
- Some options select helper subsystems (`MFD_SYSCON`, `MFD_ATMEL_SMC`, `REGMAP_MMIO`, `RESET_CONTROLLER`, `GPIOLIB`).
- Includes submenus via `source "drivers/memory/samsung/Kconfig"` and `source "drivers/memory/tegra/Kconfig"`.

Dependencies/integration:
- Encodes architecture/DT/COMPILE_TEST gating for each memory driver.
- Directly controls objects built by `drivers/memory/Makefile`.

Risks:
- Several drivers are `default ARCH_*`; enabling via architecture defaults can pull in platform-specific memory behavior unexpectedly.
- Help text shows some drivers are required for PM/runtime-critical flows (`TI_EMIF_SRAM`), so config mistakes can break suspend/resume.

Study notes:
- Useful for understanding which objects in this subtree are optional platform drivers vs shared support.

## `sources/bpf-next/drivers/memory/Makefile`
Purpose: build map from `CONFIG_*` symbols to objects in `drivers/memory`.

Important symbols/configuration:
- Standard `obj-$(CONFIG_...) += ...` mappings for all memory drivers in this subset.
- Conditional build of `of_memory.o` only when `CONFIG_DDR=y` and `CONFIG_OF`.
- Composite object: `ti-emif-sram-objs := ti-emif-pm.o ti-emif-sram-pm.o`.
- Generated header rule: `ti-emif-asm-offsets.h` from `emif-asm-offsets.s`; `clean-files += ti-emif-asm-offsets.h`.

Dependencies/integration:
- Mirrors `Kconfig`; build-time dependencies matter for generated PM code and subdirectories `samsung/` and `tegra/`.

Risks:
- The `ifeq ($(CONFIG_DDR),y)` condition means `of_memory.o` is excluded when `DDR=m`; that distinction matters for link/build expectations.
- Generated-offset flow is part of ABI-sensitive assembly/C integration for TI EMIF SRAM support.

Study notes:
- Good place to see which drivers are standalone objects vs multi-object composites.

## `sources/bpf-next/drivers/memory/atmel-ebi.c`
Purpose: Atmel/Microchip External Bus Interface driver that interprets DT child nodes, configures SMC/HSMC chip-select timing/mode registers, and populates child platform devices.

Important symbols/configuration:
- Core structs: `atmel_ebi`, `atmel_ebi_dev`, `atmel_ebi_dev_config`, capability table `atmel_ebi_caps`.
- Per-SoC capability instances (`at91sam9260_ebi_caps`, `sama5d3_ebi_caps`, `sam9x60_ebi_caps`, etc.) define available chip-selects, EBICSA register info, and config/apply callbacks.
- DT timing translation tables/macros: `timings_xlate_table`, `ATMEL_SMC_*_XLATE`.
- Config parsing: `atmel_ebi_xslate_smc_timings`, `atmel_ebi_xslate_smc_config`.
- Runtime setup: `atmel_ebi_dev_setup`, `atmel_ebi_probe`, resume reapply in `atmel_ebi_resume`.
- Driver is registered builtin via `builtin_platform_driver_probe`.

Dependencies/integration:
- Depends on syscon/regmap, Atmel matrix/SMC/HSMC helpers, clocks, DT child enumeration, and `of_platform_populate`.
- Translates `atmel,smc-*` DT properties into `struct atmel_smc_cs_conf`, optionally clears generic EBI ownership bits in EBICSA when SMC properties are applied.
- Caches per-CS effective configs so resume can restore hardware programming.

Risks:
- Timing translation uses `clk_get_rate(ebid->ebi->clk)` but applies config through `ebi->smc` helpers; if EBI clock vs SMC clock differ, timing derivation could be suspect from this file alone.
- Child misconfiguration does not fail probe globally; instead the child DT node is force-disabled via `of_update_property(status="disabled")`, which is pragmatic but mutates firmware description at runtime.
- Mixed required/optional `atmel,smc-*` property handling is strict; partial property sets become errors.

Study notes:
- The driver is more of a bus/configuration manager than a memory controller itself.
- Resume behavior relies on cached post-translation register state, not reparsing DT.

## `sources/bpf-next/drivers/memory/brcmstb_dpfe.c`
Purpose: Broadcom STB DDR PHY Front End driver that communicates with an embedded DCPU to expose RAM/DDR telemetry and, for older firmware layouts, downloads/validates DCPU firmware.

Important symbols/configuration:
- Register/mailbox protocol constants (`REG_DCPU_RESET`, `REG_TO_DCPU_MBOX`, `REG_TO_HOST_MBOX`, message RAM offsets).
- Firmware format structs/helpers: `struct dpfe_firmware_header`, `__verify_firmware`, `__write_firmware`, `__verify_fw_checksum`, `brcmstb_dpfe_download_firmware`.
- API abstraction: `struct dpfe_api` with versions `dpfe_api_old_v2`, `dpfe_api_new_v2`, `dpfe_api_v3`, per-version sysfs groups and command encodings.
- Command path: `__send_command`, `__finalize_command`, `get_msg_ptr`, `generic_show`.
- Sysfs endpoints: `dpfe_info`, `dpfe_refresh`, `dpfe_vendor`, `dpfe_dram`; handlers `show_info`, `show_refresh`, `store_refresh`, `show_vendor`, `show_dram`.
- Driver hooks: `brcmstb_dpfe_probe`, `..._resume`, `..._remove`.

Dependencies/integration:
- Depends on platform resources `dpfe-cpu`, `dpfe-dmem`, `dpfe-imem`, firmware loader, sysfs, MMIO, DT compatible matching.
- Uses mailbox-based command/response protocol; API v2 may return pointers into DCPU RAM, API v3 returns data inline in response words.
- Exposes telemetry rather than generic memory-controller tuning.

Risks:
- Protocol timing is polling-based with `msleep(1)` loops and fixed `DELAY_LOOP_MAX`; slow/failed firmware can surface as user-visible timeouts.
- Endianness handling is complex but explicit: firmware image may be LE/BE, DCPU runtime protocol is little-endian, DCPU core is big-endian.
- `store_refresh()` writes directly into returned shared memory area, so semantics depend on firmware honoring that location.
- Old/new API divergence is substantial; command encodings and reply parsing differ materially.

Study notes:
- This file mixes firmware bootstrapping, RPC, and sysfs ABI exposure.
- The `dpfe_api` table is the key to understanding how one driver supports multiple firmware generations without duplicating control flow.
