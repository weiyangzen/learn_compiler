## `sources/bpf-next/drivers/media/platform/ti/omap3isp/ispccp2.c`
- Purpose: implements the OMAP3 ISP CCP2 receiver/V4L2 subdevice, handling both sensor-fed CCP2 input and memory-fed single-shot input, plus media-entity/video-node registration and ISR flow.
- Important symbols/config: `ccp2_if_enable()`, `ccp2_mem_enable()`, `ccp2_phyif_config()`, `ccp2_vp_config()`, `ccp2_lcx_config()`, `ccp2_mem_configure()`, `ccp2_s_stream()`, `ccp2_link_setup()`. Hard limits/macros define legal sink sizes, memory-channel geometry, DPCM/raw format encodings, and the `BIT_SET()` register-field helper.
- Dependencies: relies on `isp_reg_*` MMIO helpers and register definitions from `ispreg.h`, V4L2/media graph helpers, `omap3isp_video_*`, `omap3isp_sbl_*`, `omap3isp_csiphy_*`, pipeline helpers (`isp_pipeline_ready`, `omap3isp_pipeline_set_stream`, `omap3isp_module_sync_*`), and optional `vdds_csib` regulator control.
- Integration role: this is the CCP2 bridge between upstream sensor/media pads or memory buffers and downstream CCDC/video-port consumers. Format negotiation is narrow: sink accepts RAW10 or DPCM8/RAW10, source is effectively forced to RAW10. Streaming path splits into continuous sensor mode vs single-shot memory mode.
- Risks: `ccp2_if_configure()` ignores the return value of `v4l2_subdev_call(...g_skip_top_lines...)`; `ccp2_s_stream()` calls `ccp2_if_configure()` without checking its return before enabling hardware; `ccp2_link_setup()` uses a pad-index bit hack (`2 << 16`) to distinguish remote subdevs; output enum includes `CCP2_OUTPUT_MEMORY` but visible code only supports CCDC/video-port output.
- Study notes: bandwidth throttling is adjusted from pipeline clocks/frame interval in `ccp2_adjust_bandwidth()`. Memory mode can transparently enable DPCM decompression when sink/source codes differ. The buffer ISR only handles EOF for LCM, marks pipeline idle input, and restarts single-shot pipelines if ready.

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/ispccp2.h`
- Purpose: public/internal header for the CCP2 block, defining pad indices, link-endpoint enums, per-mode config structs, and the `isp_ccp2_device` state container.
- Important symbols/config: `CCP2_PAD_SINK`, `CCP2_PAD_SOURCE`, `enum ccp2_input_entity`, `enum ccp2_output_entity`, `struct isp_interface_lcx_config`, `struct isp_interface_mem_config`, `struct isp_ccp2_device`.
- Dependencies: pulls in `linux/videodev2.h`; embeds `v4l2_subdev`, `v4l2_mbus_framefmt`, `media_pad`, `isp_video`, `regulator`, `isp_csiphy`, waitqueue/atomic state, and `enum isp_pipeline_stream_state` from other headers not shown here.
- Integration role: this is the shared ABI between CCP2 implementation and the wider OMAP3 ISP driver; it centralizes runtime state needed by streaming, registration, ISR, and format negotiation.
- Risks: `CCP2_OUTPUT_MEMORY` exists in the enum but the visible implementation comments say memory write is unsupported; that can mislead future readers. Header does not document ownership/lifetime of `phy` or `vdds_csib`.
- Study notes: `if_cfg` and `mem_cfg` mirror the two operating modes visible in `ispccp2.c`, which helps map higher-level stream state to specific hardware programming paths.

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/ispcsi2.c`
- Purpose: implements the CSI-2 receiver subdevice, context programming, IRQ handling, media links, format negotiation, and memory/video-port streaming control for CSI2A (and partly CSI2C initialization).
- Important symbols/config: `csi2_recv_config()`, `csi2_ctx_map_format()`, `csi2_ctx_config()`, `csi2_timing_config()`, `csi2_configure()`, `csi2_set_stream()`, `csi2_link_setup()`, `omap3isp_csi2_reset()`. `__csi2_fmt_map` is the key visible format-routing table indexed by pixel family, destination, decompression mode, and 3630-vs-older revision.
- Dependencies: uses V4L2/media helpers, `ispreg.h` register fields, `omap3isp_csiphy_acquire/release`, `omap3isp_sbl_enable/disable`, `omap3isp_video_*`, format metadata via `omap3isp_video_format_info()`, and generic pipeline sync helpers.
- Integration role: CSI2 sits between an external sensor/PHY and two possible outputs: memory capture and/or CCDC video-port forwarding. Context 0 is the only configured context in the visible code, even though hardware/header expose up to 8 contexts.
- Risks: `csi2_configure()` returns `-EBUSY` when already enabled, but `csi2_set_stream()` ignores that return value and continues; `omap3isp_csi2_init()` initializes `csi2c` fields for revision 15.0 but visible cleanup/register_entities only handle `csi2a`; output multiplexing policy is partly enforced by link-setup hacks rather than a clearer graph model.
- Study notes: early frame skipping is implemented by temporarily routing to memory-only/no-VP until the skip counter expires, then reprogramming the mapped format and re-enabling the context. Memory-output underrun is handled by deferring hardware restart until a new buffer is queued.

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/ispcsi2.h`
- Purpose: declares CSI-2 pixel-format IDs, IRQ enums, control/context/timing structs, pad/output constants, and the `isp_csi2_device` aggregate used by the driver.
- Important symbols/config: `enum isp_csi2_pix_formats`, `struct isp_csi2_ctx_cfg`, `struct isp_csi2_timing_cfg`, `struct isp_csi2_ctrl_cfg`, `CSI2_OUTPUT_CCDC`, `CSI2_OUTPUT_MEMORY`, `struct isp_csi2_device`.
- Dependencies: includes Linux scalar/video types; references `isp_csiphy`, `isp_video`, `isp_device`, media state, waitqueues, and pipeline stream state defined elsewhere.
- Integration role: header models CSI2 as a multi-context receiver with per-context ping/pong addresses and format state, even though visible code mostly drives `contexts[0]`.
- Risks: `ISP_CSI2_MAX_CTX_NUM` is 7 and the array size is `+ 1`, which is correct for 0..7 indexing but easy to mishandle. The `output` field is a bitmask while several helper paths assume constrained combinations.
- Study notes: `format_id` is the hardware CSI-2 format code written into `CTX_CTRL2`; `dpcm_decompress` is tracked both at device and context level, which matters when reading config paths.

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/ispcsiphy.c`
- Purpose: programs CSI PHY routing, power, timing, lane mapping, and acquisition/release lifecycle shared by CSI2 and CCP2 frontends.
- Important symbols/config: `csiphy_routing_cfg_3630()`, `csiphy_routing_cfg_3430()`, `csiphy_set_power()`, `omap3isp_csiphy_config()`, `omap3isp_csiphy_acquire()`, `omap3isp_csiphy_release()`, `omap3isp_csiphy_init()`. Timing constants `TCLK_TERM`, `TCLK_MISS`, `TCLK_SETTLE` and computed THS/TCLK fields drive PHY setup.
- Dependencies: uses `regmap` to reach SoC control/syscon routing registers, regulator API for PHY power, `ispreg.h` PHY/MMIO definitions, bus configuration from `v4l2_subdev_to_bus_cfg()`, and CSI2 reset via `omap3isp_csi2_reset()`.
- Integration role: acts as the shared ownership/serialization layer for physical camera lanes. `acquire()` enables regulator, resets receiver, binds the owning media entity, configures routing/timing/lane positions, then powers/autoswitches PHY on OMAP3630.
- Risks: routing config for 3630 is only applied on power-on path (`on == true`), whereas 3430 explicitly clears routing on release; comments explain power-domain behavior, but asymmetry is worth noting. `omap3isp_csiphy_release()` exits early on missing buscfg after lock acquisition, leaving regulator/power unchanged. Lane validation is strict but only based on visible buscfg data.
- Study notes: DDR clock estimate derives from `external_rate`, lane count, and bus width; that feeds TRM-based settle/term formulas. CCP2 and CSI2 share the same lane configuration structure path, selected from `buscfg->interface`.

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/ispcsiphy.h`
- Purpose: declares the CSI PHY wrapper object and its lifecycle helpers.
- Important symbols/config: `struct isp_csiphy` with `mutex`, owning `entity`, associated `csi2`, regulator `vdd`, register-space selectors `cfg_regs`/`phy_regs`, and `num_data_lanes`.
- Dependencies: includes `omap3isp.h`; forward-declares `isp_csi2_device` and `regulator`.
- Integration role: this header is the coordination point between sensor bus configuration, CSI2/CCP2 acquisition, and low-level PHY power/routing code.
- Risks: ownership is runtime-enforced rather than type-enforced; `entity` doubles as both lock-protected owner marker and source of pipeline/buscfg during release.
- Study notes: `cfg_regs` and `phy_regs` are not raw MMIO pointers but enum/index-like selectors consumed by `isp_reg_*` helpers.

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/isph3a.h`
- Purpose: common H3A header for AEWB and AF statistic engines, mostly register/bitfield constants plus module init/cleanup prototypes.
- Important symbols/config: AEWB packet size and saturation limit, change flags, `ISPH3A_PCR_*` bit definitions, AF register masks/shifts such as `AF_PAXW`, `AF_PAXH`, `AF_COEF_MASK*`, and init/cleanup entry points for AEWB/AF.
- Dependencies: includes `linux/omap3isp.h` for userspace-facing configuration structs/constants referenced by implementation files.
- Integration role: provides the register vocabulary used by both `isph3a_aewb.c` and `isph3a_af.c`.
- Risks: mixes AEWB and AF macros in one header, so name collisions or semantic confusion are easy when editing. Some comments still refer to “changed registers” flags not visibly used in the provided subset.
- Study notes: AF register programming is coefficient-heavy and packed; the shift/mask macros here are necessary to decode the write sequences in the AF implementation.

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/isph3a_aewb.c`
- Purpose: implements the H3A AEWB statistics subdevice on top of the generic `ispstat` framework: parameter validation, deferred register programming, enable/disable, ioctl dispatch, and initialization.
- Important symbols/config: `h3a_aewb_setup_regs()`, `h3a_aewb_validate_params()`, `h3a_aewb_set_params()`, `h3a_aewb_get_buf_size()`, `h3a_aewb_ioctl()`, `h3a_aewb_ops`. Configuration is translated into `ISPH3A_AEWWIN1`, `AEWINSTART`, `AEWINBLK`, `AEWSUBWIN`, `PCR`, and DMA buffer-start register writes.
- Dependencies: depends heavily on generic `ispstat` services (`omap3isp_stat_config`, `omap3isp_stat_request_statistics*`, `omap3isp_stat_enable`, `omap3isp_stat_init`, `omap3isp_stat_cleanup`, `omap3isp_stat_s_stream`) and AEWB config struct definitions from `linux/omap3isp.h`.
- Integration role: this module supplies per-frame AE/AWB statistics buffers/events to userspace while letting `ispstat` handle buffer/state management. Register writes are deferred until safe because many fields are busy-locked.
- Risks: `h3a_aewb_setup_regs()` silently returns when disabled, so pending updates wait until re-enable. Validation mutates user-supplied `buf_size` upward/downward. Recover configuration is minimally constructed and relies on validation to canonicalize it.
- Study notes: buffer size formula includes an extra black-data row and one unsaturated-count word per 8 windows. `config_counter`/`inc_config` tracking suggests `ispstat` exposes configuration versioning to userspace.

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/isph3a_af.c`
- Purpose: implements the H3A autofocus statistics engine using the same `ispstat` framework pattern as AEWB.
- Important symbols/config: `h3a_af_setup_regs()`, `h3a_af_validate_params()`, `h3a_af_set_params()`, `h3a_af_get_buf_size()`, `h3a_af_ioctl()`, `h3a_af_ops`. Hardware programming covers paxel geometry, IIR coefficients, focus-value mode, A-law, median filter, and buffer-start register.
- Dependencies: uses `ispstat` core helpers and AF config definitions/macros from `linux/omap3isp.h` and `isph3a.h`.
- Integration role: exposes autofocus statistics as a V4L2 subdevice/event source and manages H3A AF register state transitions around streaming.
- Risks: `h3a_af_set_params()` uses a sequence of early `goto out` checks, so any first detected difference causes a full `memcpy` of the user config; that is intentional but easy to misread as incomplete comparison logic. The visible “Hack” rejects paxel area `12` when more than 9 windows due to known corruption, so hardware quirks are baked into validation.
- Study notes: coefficient programming packs two 12-bit values per register for indices 0..9, with index 10 written separately. Buffer size is simply paxel count times `OMAP3ISP_AF_PAXEL_SIZE`, unlike AEWB’s more irregular layout.

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/isphist.c`
- Purpose: histogram statistics engine implementation with both DMA and PIO readout paths, plus `ispstat`-based parameter/configuration handling.
- Important symbols/config: `hist_reset_mem()`, `hist_setup_regs()`, `hist_buf_dma()`, `hist_buf_pio()`, `hist_buf_process()`, `hist_validate_params()`, `hist_set_params()`, `omap3isp_hist_init()`. `HIST_CONFIG_DMA` is hard-enabled at compile time.
- Dependencies: uses DMAengine (`dma_request_chan_by_mask`, `dmaengine_slave_config`, `dmaengine_prep_slave_single`), `ispstat`, `ispreg.h`, and histogram config definitions from `linux/omap3isp.h`.
- Integration role: captures per-frame histograms from the ISP hardware buffer into memory, preferring DMA when a slave-capable channel exists and falling back to PIO otherwise.
- Risks: comment notes DMA API cannot report transfer errors in the callback path. `hist_set_params()` writes `user_cfg->num_acc_frames = 1` when input was 0, but copies `user_cfg` into `cur_cfg` before that assignment, so the stored config may retain zero while runtime logic later uses `user_cfg`; that mismatch is worth scrutinizing. DMA path assumes buffer alignment/size and issues `CLEAR` before transfer.
- Study notes: histogram memory is explicitly cleared by reading it while `ISPHIST_CNT_CLEAR` is set. Accumulation is implemented in software with `wait_acc_frames`, skipping buffer extraction until the configured frame count elapses.

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/isphist.h`
- Purpose: minimal histogram module header.
- Important symbols/config: `ISPHIST_IN_BIT_WIDTH_CCDC` and `omap3isp_hist_init()/cleanup()` prototypes.
- Dependencies: includes `linux/omap3isp.h`; forward-declares `struct isp_device`.
- Integration role: exposes histogram module lifecycle to the rest of the ISP driver while leaving all detailed config structures to public UAPI headers.
- Risks: none visible beyond being intentionally thin.
- Study notes: `ISPHIST_IN_BIT_WIDTH_CCDC` is used by histogram-bin/shift calculations in `isphist.c`.

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/isppreview.c`
- Purpose: implements the OMAP3 preview engine subdevice, including parameter-table management, feature enable/config sequencing, crop/format negotiation, video-node integration, streaming state machine, and ISR-side parameter switching.
- Important symbols/config: `preview_config_*` helpers for every processing block, `preview_params_lock/unlock/switch()`, `preview_config()`, `preview_setup_hw()`, `preview_configure()`, `preview_set_stream()`, `preview_isr_buffer()`, V4L2 control handlers for brightness/contrast, and media link setup. Static tables `cfa_coef_table`, `gamma_table`, `noise_filter_table`, `luma_enhance_table` are compiled in from separate headers.
- Dependencies: uses `ispreg.h`, V4L2 controls/subdev/media APIs, `omap3isp_video_*`, SBL/subclock helpers, format metadata (`omap3isp_video_format_info()`), pipeline sync helpers, and userspace config structs from `linux/omap3isp.h`.
- Integration role: preview is the main programmable image-processing stage between raw/grayscale input and YUV output to memory or the resizer. It supports both on-the-fly CCDC input and memory-backed single-shot processing.
- Risks: parameter management is complex and lock-sensitive; it uses dual active/shadow parameter sets with per-feature busy/update bitmaps, so concurrency bugs would be subtle. `preview_link_setup()` uses the same remote-subdev index hack as other blocks. Output scaling through averager exists in hardware but is hardcoded unsupported, so source size is forced to crop size. Hardware alignment quirks are worked around in several places (64-byte input buffer alignment, crop margins, offset alignment).
- Study notes: the most important architectural idea is deferred/shadowed feature programming. Userspace updates land in the inactive parameter set, ISR swaps sets when safe, and `preview_setup_hw()` only touches the newly active subset. Crop logic intentionally assumes worst-case internal filter margins so features can toggle during streaming without renegotiating formats.

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/isppreview.h`
- Purpose: preview module header defining feature bits, pad/link enums, parameter storage structs, and the main `isp_prev_device`.
- Important symbols/config: brightness/contrast control ranges, `OMAP3ISP_PREV_CONTRAST`, `OMAP3ISP_PREV_BRIGHTNESS`, `OMAP3ISP_PREV_FEATURES_END`, `enum preview_input_entity`, `PREVIEW_OUTPUT_*`, `enum preview_ycpos_mode`, `struct prev_params`, `struct isp_prev_device`.
- Dependencies: includes `linux/omap3isp.h`, `media/v4l2-ctrls.h`, and `ispvideo.h`.
- Integration role: captures both media-graph-facing state (subdev/pads/formats/crop/video nodes) and preview-specific dynamic state (dual parameter banks, CFA order, lock, stream state).
- Risks: feature-bit namespace extends beyond public UAPI-defined bits; callers must treat the bitmask carefully. Comment mentions `params.shadow` and `underrun`, but the actual structure uses two `params[]` slots and `dmaqueue_flags`; comments lag implementation slightly.
- Study notes: `params.active` is a bitmask selecting which feature currently lives in `params[0]`; it is not a simple “active bank number”, which is easy to miss when reading the switching logic.

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/ispreg.h`
- Purpose: central register-offset and bitfield definition header for the OMAP3 ISP core and submodules visible in this subset: CCP2, CCDC, SBL, HIST, H3A, PREV, RSZ, CSI2, CSI PHY, and SoC camera-routing control registers.
- Important symbols/config: module base offsets and hundreds of register-field macros such as `ISPCCP2_*`, `ISPCSI2_*`, `ISPCSIPHY_*`, `ISPHIST_*`, `ISPH3A_*`, `ISPPRV_*`, `ISPSBL_*`. Many driver decisions in the `.c` files are direct translations of these masks/shifts.
- Dependencies: pure macro header; consumed by all hardware-facing implementation files in this manifest.
- Integration role: this file is effectively the hardware ABI for the driver. It encodes revision-specific differences, packed field layouts, power/interrupt bits, and table addresses needed for MMIO programming.
- Risks: correctness depends on the macros exactly matching silicon/TRM. Some macros encode revision-specific semantics in shared names, so misuse across revisions is possible. There are a few dense or easy-to-misread definitions, for example multi-purpose register fields and overlapping comments for 3430 vs 3630 behavior.
- Study notes: when analyzing any module here, first map helper writes back to the relevant macro family in this header. The driver style is mostly “compose a `u32` using shifts/masks from `ispreg.h`, then `isp_reg_writel()`”, so this header is the authoritative reference for visible hardware behavior.
