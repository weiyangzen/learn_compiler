## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_params.h`
Purpose: central host-side declaration point for ISP parameter storage and parameter-to-DDR helper APIs in the AtomISP CSS stack. The key type is `struct ia_css_isp_parameters`, a very large aggregate covering per-stage UDS params, many algorithm tables/configs, per-pipe DPC/DVS variants, change-tracking booleans, DDR pointer maps, and an `isp_parameters_id` used to correlate applied configs with frames.

Important symbols/configuration: `SH_CSS_MAX_STAGES`, `IA_CSS_PIPE_ID_NUM`, `IA_CSS_NUM_MEMORIES`, `config_changed[]`, `isp_mem_params_changed[][][]`, deprecated `dvs_6axis_config`/`shading_settings` fields, and default GDC LUT APIs (`sh_css_params_map_and_store_default_gdc_lut`, `sh_css_pipe_get_pp_gdc_lut`). Dependencies are heavy on CSS binary/pipeline/type headers plus kernel-specific param/table structs.

Integration role: this is the ABI-like state carrier between pipeline setup, parameter generation, and SP/ISP memory initialization. Risks/study notes: the struct mixes owned values and raw pointers, contains temporary/deprecated compatibility fields, and uses many parallel “changed” flags that are easy to desynchronize from actual payload updates.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_params_internal.h`
Purpose: tiny internal header exposing `sh_css_param_clear_param_sets()` for internal parameter state reset. It is deliberately narrower than `sh_css_params.h`, suggesting separation between public parameter layout and internal lifecycle management.

Integration role: likely used by implementation files that recycle/reset global parameter caches. Risk/study note: because only the declaration is visible, callers must rely on out-of-file behavior; this header itself carries no invariants or scope hints beyond “internal”.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_properties.c`
Purpose: fills a caller-provided `struct ia_css_properties` with hardcoded runtime properties for this ISP generation. `ia_css_get_properties()` sets `gdc_coord_one` from `gdc_get_unity(GDC0_ID) / HRT_GDC_COORD_SCALE`, marks `l1_base_is_index = true`, and forces `vamem_type = IA_CSS_VAMEM_TYPE_2`.

Dependencies: `ia_css_properties.h`, `ia_css_types.h`, `gdc_device.h`, and `assert_support.h`. Integration role: a low-level capability probe used by higher CSS layers instead of dynamic hardware discovery.

Risks/study notes: values are compile-time policy, not probed hardware state; if platform variants diverge, this function becomes a silent mismatch point.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_sp.c`
Purpose: host-side construction and control of SP/ISP pipeline execution state. It owns global mutable staging objects (`sh_css_sp_group`, `sh_css_sp_stage`, `sh_css_isp_stage`, `per_frame_data`), converts host `ia_css_pipeline_stage`/`ia_css_frame` state into SP-visible DMEM/DDRx layouts, pushes command/state blocks, manages buffer descriptors, and starts SP execution.

Important symbols/configuration: `store_sp_stage_data`, `sh_css_sp_init_pipeline`, `sh_css_sp_start_raw_copy`, `sh_css_sp_start_isys_copy`, `sh_css_sp_start_isp`, `sh_css_write_host2sp_command`, `sh_css_update_host2sp_*`, IRQ mask helpers, and `sp_running`. Dependencies span nearly the entire AtomISP CSS subsystem: binaries, buffers, MMU/MMIO helpers, event/queue APIs, firmware descriptors, input formatter config, and Bayer I/O configuration.

Integration role: this is the orchestration layer between high-level pipeline assembly and low-level SP firmware consumption. Risks/study notes: it is highly stateful and global, mixes per-thread/per-pipe data with process-wide globals, has many format whitelists and manual copies, and contains explicit FIXME/temporary paths (`delay_frames` nullability, per-pipe DPC workaround, preview downscale workaround) that are good bug-hunting entry points.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_sp.h`
Purpose: public interface for the SP-control implementation in `sh_css_sp.c`. It declares pipeline init/uninit, SP boot/start, host-to-SP frame/metadata updates, DMA debug controls, input formatter/sync generator programming, and exposes the global staging structs.

Important symbols: `sh_css_sp_init_pipeline`, `sh_css_sp_start_isp`, `sh_css_write_host2sp_command`, `sh_css_update_host2sp_offline_frame`, `sh_css_sp_set_if_configs`, `sh_css_sp_reset_global_vars`, and the `extern` globals. Integration role: this header is the contract used by other CSS modules to feed SP firmware.

Risks/study notes: exposing mutable globals (`sh_css_sp_group`, `sh_css_sp_stage`, `sh_css_isp_stage`) increases cross-module coupling and makes call ordering important.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_stream_format.c`
Purpose: converts `enum atomisp_input_format` to the number of bits per subpixel. `sh_css_stream_format_2_bits_per_subpixel()` is a pure mapping function with grouped cases for RGB, YUV, RAW, binary, and user-defined formats.

Integration role: used where input-format-derived bandwidth, packing, or formatter configuration needs a normalized bit depth. Risk/study note: unknown/default returns `0`, so callers must treat zero as error/unsupported rather than a valid bit depth.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_stream_format.h`
Purpose: declaration wrapper for `sh_css_stream_format_2_bits_per_subpixel()`. Dependency is only `<ia_css_stream_format.h>`.

Integration role: lightweight public entry point for format-to-bit-depth conversion. Study note: no extra validation contract is documented here; semantics come entirely from the `.c` switch.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_struct.h`
Purpose: defines the global `struct sh_css` runtime container and `extern struct sh_css my_css`. It holds active/all pipe arrays, allocator hooks, flush hooks, ISP2401 extended alloc/free hooks, continuous-capture/MIPI bookkeeping, IRQ mode, SP binary address, and hardware type (`IPU_2400`/`IPU_2401`).

Integration role: shared global process state for the CSS host stack. Dependencies include public pipe/frame/queue/IRQ APIs and `system_local.h`.

Risks/study notes: this is a classic global-state nexus; comments already note array sizing ambiguity (`active_pipes` vs max SP threads), and the embedded function pointers mean allocator behavior is runtime-swappable.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_uds.h`
Purpose: declares compact ABI structs for UDS/crop metadata: `struct sh_css_uds_info` and `struct sh_css_crop_pos`. The bit-size macros document expected packed widths (`4 * 16`, `2 * 16`).

Integration role: shared type definitions used in pipeline-global and internal CSS code when scaling/cropping metadata must cross module boundaries. Study note: the explicit size macros suggest firmware/layout coupling; field order changes would be ABI-sensitive.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_version.c`
Purpose: builds a user-visible CSS version string with firmware suffix. `ia_css_get_version()` selects `ISP2400_CSS_VERSION_STRING` vs `ISP2401_CSS_VERSION_STRING`, appends `"FW:"`, `sh_css_get_fw_version()`, and `"; "`.

Dependencies: AtomISP public headers, version-data headers, error codes, and firmware version provider. Integration role: reporting/diagnostic API.

Risks/study notes: uses `strscpy` plus `strcat`; the preflight size check is meant to make that safe, so any future suffix format changes must also update the check.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/str2mem_defs.h`
Purpose: register/bitfield definitions for a “stream to memory” block. It defines command encoding bits (`_STR2MEM_*_CMD`), count/CRUN masks, register IDs, and register alignment.

Integration role: low-level binary-tooling/hardware programming constants used by register access code elsewhere. Study note: these are raw hardware values; correctness depends on external consumers matching the same packing.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/streaming_to_mipi_defs.h`
Purpose: bit-position definitions for a streaming-to-MIPI word layout. Fields cover valid bits, SOL/EOL/SOF/EOF markers, channel-id LSB, and data-A LSB.

Integration role: shared hardware/protocol layout metadata for stream formatting or simulation code. Risk/study note: there are no masks/helpers here, only bit positions, so consumers must reconstruct packing carefully.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/system_global.h`
Purpose: master hardware-topology header for AtomISP. It defines bus-width constants, burst limits/workarounds, memory counts, and many device/port/channel enums (`DDR0_ID`, `SP0_ID`, `GDC0_ID`, `MIPI_PORT*`, ISYS2401 IDs, etc.).

Integration role: common ABI/configuration foundation for both host and SP-side code; array sizes and register-base tables elsewhere key off these enum terminators. Dependencies include `hive_isp_css_defs.h`, type support, and deprecated `hive_types.h`.

Risks/study notes: this file is high fan-out and ABI-sensitive; enum order/values and `IA_CSS_NUM_MEMORIES` are contract material, and mixed 2400/2401 content increases accidental cross-generation misuse risk.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/system_local.c`
Purpose: concrete address-map definition file for the IDs declared in `system_global.h`. It initializes `*_BASE` arrays for ISP, SP, MMU, DMA, IRQ, GDC, input system, CSI FE/BE, pixelgen, Stream2MMIO, and related blocks.

Integration role: platform-specific hardware binding layer used by register/MMIO helpers. Risks/study notes: these literal addresses are effectively silicon ABI; there is no runtime indirection or validation.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/system_local.h`
Purpose: declarations for the address-base arrays/constants defined in `system_local.c`, plus `GP_FIFO_BASE`. It also conditionally enables `HRT_USE_VIR_ADDRS` for custom hosts.

Integration role: public include for modules that need symbolic hardware base addresses. Study note: this header is thin, but because the arrays are global and index by enums, it inherits the enum-stability requirement from `system_global.h`.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/timed_controller_defs.h`
Purpose: trivial register definitions for a timed-controller block. It currently exposes only `_HRT_TIMED_CONTROLLER_CMD_REG_IDX` and `_HRT_TIMED_CONTROLLER_REG_ALIGN`.

Integration role: low-level hardware helper constants. Study note: the tiny API surface suggests either a very simple block or that most semantics live elsewhere.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/version.h`
Purpose: compile-time HRT version tagging via `HRT_VERSION_MAJOR`, `HRT_VERSION_MINOR`, and `HRT_VERSION`. Integration role: build-time compatibility/version reporting macro header.

Study note: `HRT_VERSION 1_4` is token-style, not numeric decimal, so consumers likely use it in preprocessor/string contexts rather than arithmetic.

## `sources/bpf-next/drivers/staging/media/av7110/Kconfig`
Purpose: build configuration for the legacy AV7110 full-featured DVB driver and its private `sp8870` frontend dependency. It defines `DVB_AV7110_IR`, `DVB_AV7110`, `DVB_AV7110_OSD`, and conditionally scoped `DVB_SP8870`.

Important configuration: `DVB_AV7110` depends on `DVB_CORE && PCI && I2C && VIDEO_DEV`, selects multiple frontend helpers under `MEDIA_SUBDRV_AUTOSELECT`, and documents required external firmware. Integration role: controls which source files compile and whether OSD/IR/SP8870 codepaths are live.

Risks/study notes: firmware is mandatory at runtime, and `DVB_SP8870` is intentionally scoped under `if DVB_AV7110`, so its availability is not general-purpose.

## `sources/bpf-next/drivers/staging/media/av7110/Makefile`
Purpose: build recipe for the AV7110 driver objects. It assembles `dvb-ttpci-objs`, conditionally adds `av7110_ir.o`, exposes `dvb-ttpci.o` under `CONFIG_DVB_AV7110`, and separately builds `sp8870.o`.

Integration role: the object list reflects subsystem partitioning: core, v4l, AV, CA, hardware interface, ipack, and filter logic. Study note: `ccflags-y` pulls in headers from several media subtrees, so this driver is tightly tied to legacy in-tree frontend/tuner infrastructure.

## `sources/bpf-next/drivers/staging/media/av7110/av7110.c`
Purpose: monolithic core driver for SAA7146-based AV7110 cards. It handles module params, firmware acquisition/validation, PCI attach/detach, interrupt/tasklet plumbing, demux/filter control, frontend selection, ARM crash recovery, budget/full-TS modes, and DVB device registration.

Important symbols/configuration: `FE_FUNC_OVERRIDE`, `init_av7110_av`, `arm_thread`, `DvbDmxFilterCallback`, `gpioirq`/`debiirq`/`vpeirq`, `ChangePIDs`, `StartHWFilter`/`StopHWFilter`, `frontend_init`, `av7110_attach`, and the `pci_tbl`. Dependencies are broad: DVB core, many specific frontend drivers, SAA7146, firmware API, I2C, ringbuffers, and companion local modules.

Integration role: this is the top-level device orchestrator that binds hardware, firmware protocol, demux/AV/CA submodules, and frontend variants. Risks/study notes: it is extremely stateful and branch-heavy, uses many hardware magic constants, mixes transport, UI, tuner, DMA, and recovery logic in one TU, and carries old-hardware compatibility paths (`budgetpatch`, `full_ts`) that deserve careful regression study.

## `sources/bpf-next/drivers/staging/media/av7110/av7110.h`
Purpose: central internal header for the AV7110 driver family. It defines debug macros, helper structs (`av7110_p2t`, `dvb_video_events`, `infrared`), and the large `struct av7110` containing all device, buffer, demux, frontend, firmware, recovery, and synchronization state.

Important symbols: `struct av7110` fields for tasklets, ringbuffers, `ci_slot`, `demux`/`demux1`, `full_ts`, `arm_*` firmware state, saved FE callbacks, and exported helpers like `ChangePIDs`, `i2c_writereg`, `av7110_init_v4l`. Integration role: shared state contract for `av7110.c`, `_av.c`, `_ca.c`, `_hw.c`, and IR/V4L helpers.

Risks/study notes: the struct is wide and cross-cutting, so lock discipline (`debilock`, `dcomlock`, `pid_mutex`, `ioctl_mutex`) is critical; callback overrides also mean frontend ops are dynamically interposed.

## `sources/bpf-next/drivers/staging/media/av7110/av7110_av.c`
Purpose: audio/video playback, recording, PES/TS adaptation, decoder write path, video-event queueing, and DVB audio/video device ioctls. It implements AV state transitions (`av7110_av_start_play`, `av7110_av_start_record`, `av7110_av_stop`), ringbuffer-fed decoder writes, PES-to-TS repacking, still-picture playback, and ioctl-driven trick modes.

Important symbols: `av7110_record_cb`, `av7110_pes_play`, `av7110_set_volume`, `av7110_set_vidmode`, `av7110_p2t_write`, `write_ts_to_decoder`, `dvb_video_ioctl`, `dvb_audio_ioctl`, and registration helpers. Dependencies include `av7110_hw.h`, `av7110_ipack.h`, DVB ringbuffer/demux APIs, and firmware commands.

Integration role: sits between user-facing DVB audio/video devices and the firmware-controlled MPEG decoder. Risks/study notes: PES header parsing and fragment carry-over are subtle, several paths distinguish demux vs memory source at runtime, and ioctl behavior is tightly coupled to firmware version/state.

## `sources/bpf-next/drivers/staging/media/av7110/av7110_av.h`
Purpose: declaration header for AV helpers and registration hooks. It exposes play/record/stop, volume/video mode control, PES/TS conversion helpers, decoder write entrypoint, event injection, and module init/exit functions.

Integration role: narrow interface used by the core driver and possibly V4L glue. Study note: this header reflects that most AV logic is intentionally encapsulated in `av7110_av.c`; only operational entrypoints are exported.

## `sources/bpf-next/drivers/staging/media/av7110/av7110_ca.c`
Purpose: Common Access / Common Interface support for AV7110. It parses CI status messages (`CI_handle`), implements link-layer ringbuffer transport (`ci_ll_*`), exposes DVB CA device file ops, and programs descrambler keys via `CA_SET_DESCR`.

Important symbols: `CI_handle`, `ci_get_data`, `ci_ll_init/reset/read/write`, `dvb_ca_ioctl`, and `av7110_ca_init/register`. Dependencies are `av7110_hw.h`, DVB ringbuffer and CA APIs, and firmware command transport.

Integration role: user-space CA access path plus firmware-facing CI message buffering. Risks/study notes: only a subset of CA ioctls is meaningful, buffering is fixed-size and manual, and slot handling is hardcoded to `MAX_CI_SLOTS == 2`.

## `sources/bpf-next/drivers/staging/media/av7110/av7110_ca.h`
Purpose: small header exposing CA/CI helpers and lifecycle hooks. Integration role: lets the core driver call into CA registration and message handlers without sharing implementation details.

Study note: like `av7110_av.h`, it keeps exported surface area small; the real protocol complexity lives in the `.c` file.

## `sources/bpf-next/drivers/staging/media/av7110/av7110_hw.c`
Purpose: low-level hardware and firmware transport layer for AV7110. It implements DEBI read/write, ARM bootstrapping (`av7110_bootarm`, `load_dram`), firmware command send/request/query (`av7110_fw_cmd`, `av7110_fw_request`), firmware version discovery, DiSEqC command transport, and extensive OSD helper logic under `CONFIG_DVB_AV7110_OSD`.

Important symbols/configuration: `MAX_XFER_SIZE`, `waitdebi`, `_NOHANDSHAKE`, `av7110_wait_msgstate`, `__av7110_send_fw_cmd`, `av7110_firmversion`, `av7110_diseqc_send`, and OSD helpers such as `LoadBitmap`, `OSDSetPalette`, `av7110_osd_cmd`. Dependencies include SAA7146 register access, firmware loading, DEBI mailbox protocol, and the AV7110 local headers.

Integration role: this is the protocol/hardware substrate used by the higher AV, CA, and core driver layers. Risks/study notes: polling/timeouts and firmware-version branches dominate correctness, magic register constants are pervasive, and the OSD path combines user-copy, firmware queues, and stateful bitmap loading in ways that are historically fragile.
