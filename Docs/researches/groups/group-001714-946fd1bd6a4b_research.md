## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_encoder_phys.h`
Defines the common physical-encoder contract for DPU display outputs: split-role and enable-state enums, IRQ slots, the `dpu_encoder_phys_ops` vtable, base `struct dpu_encoder_phys`, and WB/CMD subclasses plus init/wait helper prototypes. Key integration points are cached mode state, CTL/INTF/PINGPONG/WB/CDM hardware handles, IRQ bookkeeping (`pending_kickoff_cnt`, `pending_ctlstart_cnt`, waitqueues), and helpers like `dpu_encoder_phys_inc_pending()` and `dpu_encoder_helper_get_3d_blend_mode()`; risk centers on async state transitions and master/slave mode assumptions, especially around `DPU_ENC_ERR_NEEDS_HW_RESET` and split-panel behavior.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_encoder_phys_cmd.c`
Implements command-mode physical encoder behavior around TE/vblank, pingpong-done, CTL_START, and underrun IRQs, with tight coupling to `dpu_core_irq`, `dpu_hw_intf`, `dpu_hw_pingpong`, and `dpu_hw_ctl`. Important flow is `atomic_mode_set` populating IRQ indices, `_dpu_encoder_phys_cmd_update_intf_cfg()` programming CTL/interface state, `prepare_for_kickoff()` waiting for prior tx completion and disabling autorefresh, and timeout handlers escalating to `DPU_ENC_ERR_NEEDS_HW_RESET`; study the master-only vblank registration, `has_intf_te` split by core version, and refcounted IRQ enable/disable for race risks.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_encoder_phys_vid.c`
Implements video-mode encoder setup and teardown: DRM mode translation into interface timing, programmable fetch, flush programming, vblank completion, and timing-engine enable/disable sequencing. Key dependencies are format lookup/DSC helpers, CTL flush APIs, INTF timing APIs, and snapshot-on-failure paths; main risks are timing math correctness, split/420 horizontal halving, dual-CTL single-flush exceptions, and disable paths that rely on extra vsync waits to guarantee latch completion.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_encoder_phys_wb.c`
Implements writeback physical encoder handling for WB_DONE IRQs, QoS/OT/CDP setup, framebuffer/job preparation, CDM/CWB hookup, and CTL flush programming for writeback commits. Important symbols are `dpu_encoder_phys_wb_prepare_wb_job()`, `dpu_encoder_phys_wb_setup_*()` helpers, WB IRQ refcounting, and timeout promotion to `DPU_ENC_ERR_NEEDS_HW_RESET`; risks are job/null validation, legacy reset being explicitly unimplemented for pre-5.0 targets, and correctness of plane-address swapping for planar chroma formats.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_formats.c`
Provides framebuffer layout derivation for linear and UBWC/tiled formats by computing per-plane pitches, sizes, total size, and DMA/IOMMU addresses from `drm_framebuffer` plus `msm_format`. The critical logic is `_dpu_get_v_h_subsample_rate()`, UBWC-specific tile/meta math, linear subsampling validation, and address remapping for UBWC YUV/RGB layouts; risks are strict width/height divisibility checks, pitch validation against user-provided pitches, and subtle format-specific plane ordering.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_formats.h`
Small public header exposing `dpu_find_format()`, `dpu_format_populate_addrs()`, and `dpu_format_populate_plane_sizes()` for other DPU blocks. Its main study value is that format validation is a simple linear scan over catalog-provided DRM fourcc arrays, so supported-format policy lives in catalog/config rather than here.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_catalog.c`
This is the static hardware-description table source: feature bit masks, supported format arrays, SSPP/MIXER/DSPP/PINGPONG/DSC/CDM/VBIF/PERF sub-block definitions, QoS LUTs, and per-generation catalog includes. Integration role is foundational: higher layers consult these constant tables to decide capabilities, register block layouts, IRQ presence, and format support; risk is configuration drift because many generation-specific masks and tables are hardcoded here and must match silicon/register programming precisely.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_catalog.h`
Declares the catalog ABI used across the DPU driver: feature enums, block-info structs, per-block capability/config structs, performance/QoS/CDP/VBIF descriptors, and the top-level `struct dpu_mdss_cfg`. This header is the schema that ties catalog data to runtime hardware objects; study the many feature-bit enums and flush/format/perf-related structs because nearly every other file branches on `mdss_ver`, block features, or catalog-provided function data.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_cdm.c`
Implements low-level CDM register programming for chroma downsampling plus CSC and optional HDMI packer setup, with generation-gated pingpong binding. Core paths are `dpu_hw_cdm_setup_cdwn()`, `dpu_hw_cdm_enable()`, and `dpu_hw_cdm_bind_pingpong_blk()`; risks are strict YUV-only enable, unsupported `CHROMA_H1V2` for HDMI output, and many bitfield/register writes whose validity depends on correct `dpu_hw_cdm_cfg` population.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_cdm.h`
Defines the CDM configuration model: output dimensions/bit depth, horizontal and vertical downsample methods, target output type, bound pingpong, and the `dpu_hw_cdm_ops` interface. Integration is narrow but important for WB/HDMI paths that need chroma downsampling; study the enums because callers must translate format/topology decisions into these exact hardware-facing options.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_ctl.c`
Implements CTL-path register programming: pending flush bookkeeping, trigger/start/reset control, blendstage mapping, active block programming, and two generations of interface-config and flush semantics. The highest-value symbols are the `update_pending_flush_*` family, `trigger_flush[_v1]`, `setup_blendstage()`, `reset_intf_cfg_v1()`, and init-time ops selection based on `core_major_ver`; risks are numerous magic bit positions, divergent pre/post-5.0 register models, and the fact that pending masks are software-cached state that must stay synchronized with hardware and higher-level commit ordering.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_ctl.h`
Declares the CTL hardware API and state container: `dpu_hw_intf_cfg`, `dpu_hw_stage_cfg`, the large `dpu_hw_ctl_ops` vtable, and cached pending-flush fields inside `struct dpu_hw_ctl`. This is the central contract between encoder logic and CTL register code; study it alongside `dpu_hw_ctl.c` because most encoder paths interact only through these ops, not by touching CTL registers directly.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_cwb.c`
Implements the minimal CWB mux block by programming `CWB_MUX` and `CWB_MODE` based on pingpong source and input tap (`LM_OUT` or `DSPP_OUT`). Integration is simple and hardware-facing, but risk exists in silent early returns on invalid config and in the assumption that pingpong enums map directly into the mux encoding.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_cwb.h`
Defines the CWB mux API: selectable input mode, setup struct, ops table, and lightweight hardware object wrapper. Study notes are mostly about topology: this block is just a mux/control point, so higher-level correctness depends on callers supplying the right pingpong source and tap point.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_dsc.c`
Implements DSC register programming for one hardware generation, covering enable/disable, picture/slice/rate-control fields, threshold arrays, and optional pingpong binding on newer cores. Important dependencies are `drm_dsc_config`, DRM DSC helper math, and catalog feature bits; risks are dense bit packing and special handling of command mode, 10bpc, and split/multiplex modes where small arithmetic mistakes would program an invalid encoder state.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_dsc.h`
Defines the generic DSC hardware object and vtable plus topology mode flags (`SPLIT_PANEL`, `MULTIPLEX`, `VIDEO`). Integration role is to abstract per-version DSC register layouts while keeping higher layers on one API; notable study point is that both `dpu_hw_dsc_init()` and `dpu_hw_dsc_init_1_2()` implement this same contract.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_dsc_1_2.c`
Provides an alternate DSC implementation for DSC 1.2-era hardware with different register layout and more explicit wrapper/encoder programming. Key logic is `_dsc_calc_output_buf_max_addr()`, `dpu_hw_dsc_config_1_2()`, packed threshold writes, and always-available pingpong binding; risks are mode-dependent slice-count adjustment, native 420/422 handling doubling effective BPP, and the many packed RC threshold fields.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_dspp.c`
Implements two DSPP features: PCC matrix programming and GC LUT upload/enable. Dependencies are the DSPP sub-block bases from catalog and raw register writes through `DPU_REG_WRITE`; risk is straightforward but hardware-sensitive, especially around disabling vs enabling blocks and writing full 512-entry LUTs in order.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_dspp.h`
Declares PCC and gamma-correction configuration structs plus the `dpu_hw_dspp_ops` API. This header is small but defines the user/kernel-side data shape for color processing programming, including fixed LUT sizes and the `PGC_8B_ROUND` flag.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_interrupts.c`
Implements the shared DPU interrupt controller abstraction: generation-specific interrupt-register maps, top-level IRQ handler, enable/disable/read helpers, callback registration, and debugfs accounting. The critical integration pieces are `dpu_core_irq_register_callback()`/`unregister_callback()`, `dpu_core_irq()`, and `dpu_hw_intr_init()` choosing legacy/7xxx/13xx tables from catalog version; risks are hard single-callback-per-IRQ enforcement, lock-sensitive RMW of cached enable masks, and precise mapping between abstract IRQ indices and register/bit positions.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_interrupts.h`
Defines the interrupt namespace and storage model: interrupt register groups, `DPU_IRQ_IDX/REG/BIT` macros, per-IRQ callback/count entries, and the `dpu_hw_intr` container. Study notes: the rest of the display stack never uses raw register offsets directly, it uses these synthetic IRQ indices, so understanding this mapping is necessary to follow encoder IRQ setup.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_intf.c`
Implements timing-engine and tearcheck programming for output interfaces: video timing registers, programmable fetch, pingpong muxing, status/frame/line readback, MISR, TE/autorefresh control, vsync-source selection, and command-mode config2 programming. Integration is broad with video/cmd encoders and catalog-driven generation checks; main risks are complex timing math, DP-vs-DSI special cases, compressed/widebus data-window calculations, and polling-based autorefresh disable sequencing.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_intf.h`
Declares the interface timing/status/config structs and the `dpu_hw_intf_ops` API used by encoders. The important configuration surface is `dpu_hw_intf_timing_params` plus tearcheck/autorefresh hooks; study it as the abstraction layer between DRM mode semantics and hardware timing/TE register programming.
