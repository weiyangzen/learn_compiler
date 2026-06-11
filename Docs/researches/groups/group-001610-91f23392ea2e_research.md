## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_umc_v12_0.h`
- Purpose: AMD RAS UMC v12.0 address-decoding/header contract for HBM bad-page handling and ACA/MCA error-address interpretation.
- Important symbols/configuration: register field masks/shifts for `MCA_UMC_UMC0_MCUMC_ADDRT0` and `MCMP1_IPIDT0`; topology constants like `UMC_V12_0_CHANNEL_INSTANCE_NUM`, `UMC_V12_0_TOTAL_CHANNEL_NUM`, `SOCKET_LFB_SIZE`; extensive PA/row/bank/channel bit maps and conversion macros such as `UMC_V12_0_SOC_PA_TO_*`, `*_TO_PA`, `ACA_IPID_*`, `ACA_ADDR_2_ERR_ADDR`.
- Dependencies/integration: includes `ras.h`; exports `ras_umc_func_v12_0` plus bad-page query APIs, so this is a chip-specific helper layer used by the AMD RAS core implementation elsewhere.
- Risks/study notes: this file is entirely macro-driven and hardware-layout-sensitive; a wrong bit definition silently corrupts address translation, hashing, retirement loops, or ACA routing. Study the bank/channel hash macros and the bad-page retirement constants first, because they encode non-obvious hardware policy.

## `sources/bpf-next/drivers/gpu/drm/arm/Kconfig`
- Purpose: top-level DRM ARM device menu for selecting ARM display drivers.
- Important symbols/configuration: `DRM_HDLCD`, `DRM_HDLCD_SHOW_UNDERRUN`, `DRM_MALI_DISPLAY`; dependencies on `DRM`, `OF`, architecture guards, `COMMON_CLK`; selects `DRM_CLIENT_SELECTION`, `DRM_KMS_HELPER`, `DRM_GEM_DMA_HELPER`, and `VIDEOMODE_HELPERS` where needed.
- Dependencies/integration: pulls in `drivers/gpu/drm/arm/display/Kconfig`, so Komeda config is nested under this menu.
- Risks/study notes: Kconfig `select` usage means enabling these drivers implicitly enables core DRM helpers; review this when trimming kernel configs or debugging unexpected symbol enablement.

## `sources/bpf-next/drivers/gpu/drm/arm/Makefile`
- Purpose: build wiring for ARM DRM objects and subdirectories.
- Important symbols/configuration: `hdlcd-y`, `mali-dp-y`, `obj-$(CONFIG_DRM_HDLCD)`, `obj-$(CONFIG_DRM_MALI_DISPLAY)`, `obj-$(CONFIG_DRM_KOMEDA) += display/`.
- Dependencies/integration: `DRM_KOMEDA` is built as the `display/` subtree, while HDLCD and Mali-DP are flat object lists in this directory.
- Risks/study notes: object aggregation order matters for unresolved symbols and link grouping; this file is the bridge between Kconfig selection and the Komeda subtree build.

## `sources/bpf-next/drivers/gpu/drm/arm/display/Kbuild`
- Purpose: thin build handoff for the ARM display subtree.
- Important symbols/configuration: only `obj-$(CONFIG_DRM_KOMEDA) += komeda/`.
- Dependencies/integration: enables the `komeda/` directory only when `DRM_KOMEDA` is selected.
- Risks/study notes: no standalone logic here; useful mainly to trace the build path from top-level ARM DRM config into Komeda sources.

## `sources/bpf-next/drivers/gpu/drm/arm/display/Kconfig`
- Purpose: declares the Komeda DRM driver config option.
- Important symbols/configuration: `DRM_KOMEDA` tristate, depends on `DRM && OF && COMMON_CLK`, selects common DRM/KMS/DMA helper infrastructure.
- Dependencies/integration: pairs with the `display/Kbuild` and `komeda/Makefile` chain to materialize the Komeda driver.
- Risks/study notes: help text says D71 only, but the source later also accepts D32 and Linlon D6 compatibles through the same identify path.

## `sources/bpf-next/drivers/gpu/drm/arm/display/include/malidp_io.h`
- Purpose: low-level MMIO helpers for Mali/Komeda register access.
- Important symbols/configuration: `malidp_read32`, `malidp_write32`, `malidp_write64`, `malidp_write32_mask`, `malidp_write_group`.
- Dependencies/integration: wraps Linux `readl`/`writel`; used broadly in D71 and Komeda code to abstract register width and offset handling.
- Risks/study notes: `offset >> 2` assumes 32-bit register spacing and `u32 __iomem *base`; `write64` is split into two 32-bit writes with no explicit barrier/locking, so register semantics must tolerate that ordering.

## `sources/bpf-next/drivers/gpu/drm/arm/display/include/malidp_product.h`
- Purpose: product/core ID encoding helpers plus a compact config-ID union used in sysfs.
- Important symbols/configuration: `MALIDP_CORE_ID(...)` and extractors; product IDs `MALIDP_D71_PRODUCT_ID`, `MALIDP_D32_PRODUCT_ID`, `LINLONDP_D6_PRODUCT_ID`; `union komeda_config_id` bitfields for line size, pipelines, scalers, layers, rich layers.
- Dependencies/integration: consumed by device identification and sysfs reporting.
- Risks/study notes: bitfield layout in `union komeda_config_id` is ABI/compiler-layout-sensitive in theory, but here it is only used to synthesize a value locally for display.

## `sources/bpf-next/drivers/gpu/drm/arm/display/include/malidp_utils.h`
- Purpose: small utility macros/types shared across Komeda/Mali display code.
- Important symbols/configuration: `has_bit`, `has_bits`, `dp_wait_cond`; `struct malidp_range`, `set_range`, `malidp_in_range`.
- Dependencies/integration: used throughout validation and polling paths, especially clock/opmode/TBU waits and size-range checks.
- Risks/study notes: `dp_wait_cond` reevaluates its condition expression multiple times; callers must avoid expressions with side effects.

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/Makefile`
- Purpose: build manifest for the Komeda driver and D71-specific backend.
- Important symbols/configuration: `ccflags-y` includes local `include` directories; `komeda-y` lists common core files; D71 support comes from `d71/d71_dev.o` and `d71/d71_component.o`.
- Dependencies/integration: compiles a single `komeda.o` from generic core plus D71-specific implementation.
- Risks/study notes: the include path setup makes `display/include` effectively part of the internal Komeda API surface.

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/d71/d71_component.c`
- Purpose: D71 hardware-component implementation for block probing, register programming, validation, and debug dumping.
- Important symbols/configuration: `get_resources_id`, `get_valid_inputs`, per-block init/update/disable/dump functions for layers, writeback layers, compiz, scalers, splitter, merger, improc, timing controller; `d71_probe_block`; `d71_pipeline_funcs`.
- Dependencies/integration: depends on `d71_dev.h`, `d71_regs.h`, `komeda_*` core state structs, `malidp_io.h`, framebuffer/color-management helpers. It is the chip backend that translates generic Komeda atomic state into D71 register writes.
- Risks/study notes: dense register programming with many hardware special cases: AFBC address handling, YUV upsampling choice, split-scaling phase math, line-size derivation, and dual-link timing. The most important study path is `*_init` for topology discovery, then `*_update` for runtime programming, then `*_dump` for observability.

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/d71/d71_dev.c`
- Purpose: D71 chip-level driver logic for identification, IRQ handling, resource enumeration, opmode control, reset, and IOMMU/TBU connect-disconnect.
- Important symbols/configuration: `d71_irq_handler`, `d71_enable_irq`, `d71_change_opmode`, `d71_flush`, `d71_reset`, `d71_enum_resources`, `d71_init_fmt_tbl`, `d71_connect_iommu`, `d71_identify`; large `d71_format_caps_table`.
- Dependencies/integration: ties generic `komeda_dev_funcs` to D71 hardware; uses `d71_component.c` for block probing and `d71_regs.h` for all MMIO definitions.
- Risks/study notes: IRQ decoding and status clearing are per-block and easy to get wrong; opmode/TBU transitions rely on polling and exact status bits. The format table is also critical because it defines user-visible format/modifier/rotation capability.

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/d71/d71_dev.h`
- Purpose: D71 private device/pipeline structure definitions and chip-level function declarations.
- Important symbols/configuration: `struct d71_pipeline`, `struct d71_dev`, `to_d71_pipeline`, declarations for `d71_probe_block`, `d71_read_block_header`, `d71_dump`, `d71_pipeline_funcs`.
- Dependencies/integration: bridges generic Komeda objects with D71-private register block pointers like `lpu_addr`, `cu_addr`, `dou_addr`.
- Risks/study notes: mostly structural glue; the key thing to track is which register block pointers are populated during enumeration and later assumed non-null in IRQ/update paths.

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/d71/d71_regs.h`
- Purpose: authoritative D71 register map, field macros, block-type enums, limits, and hardware constants.
- Important symbols/configuration: common block offsets (`BLK_*`), functional block registers (`CU_*`, `SC_*`, `BS_*`, `IPS_*`), block-type enum `d71_blk_type`, component limits like `D71_MAX_PIPELINE`, `D71_BLOCK_SIZE`, `D71_DEFAULT_PREPRETCH_LINE`, `struct block_header`.
- Dependencies/integration: foundational header for all D71 code; nearly every MMIO access in the backend uses these definitions.
- Risks/study notes: this is the hardware ABI. Study block-type encoding, input/output ID conventions, and control/status bits first; mistakes here propagate everywhere.

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_color_mgmt.c`
- Purpose: color-management coefficient generation for YUV->RGB conversion, forward gamma LUT compression, and CTM conversion.
- Important symbols/configuration: static coefficient tables for BT601/709/2020; `komeda_select_yuv2rgb_coeffs`; sectorized LUT compression via `drm_lut_to_coeffs`; exported `drm_lut_to_fgamma_coeffs` and `drm_ctm_to_coeffs`.
- Dependencies/integration: used by D71 layer/improc programming when color-management state changes.
- Risks/study notes: returns `NULL` for unknown YUV encodings, so callers rely on DRM state selecting supported encodings. The LUT compression is hardware-specific: it samples fixed sector boundaries rather than uploading the full DRM LUT.

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_color_mgmt.h`
- Purpose: public interface and constants for Komeda color-management helpers.
- Important symbols/configuration: coefficient count/precision constants such as `KOMEDA_N_YUV2RGB_COEFFS`, `KOMEDA_N_GAMMA_COEFFS`, `KOMEDA_N_CTM_COEFFS`; three exported helper prototypes.
- Dependencies/integration: included by pipeline and D71 code to size state arrays and call conversion helpers.
- Risks/study notes: constant sizes are part of the internal contract between generic state builders and D71 register writers.

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_crtc.c`
- Purpose: DRM CRTC implementation for Komeda: atomic check/enable/disable/flush, mode validation/fixup, clock management, bridge hookup, and event handling.
- Important symbols/configuration: `komeda_crtc_atomic_check`, `komeda_crtc_prepare/unprepare`, `komeda_crtc_handle_event`, `komeda_crtc_atomic_enable/disable/flush`, `komeda_crtc_mode_valid/fixup`, `komeda_kms_setup_crtcs`, `komeda_kms_add_crtcs`.
- Dependencies/integration: coordinates generic DRM atomic helpers with `komeda_dev_funcs`, pipeline state builders, runtime PM, pixel/aclk clocks, and optional writeback connectors.
- Risks/study notes: disable is intentionally two-phase because some D71 shadow registers do not latch when the display output is already turning off. This file is the main bridge from DRM atomic sequencing to hardware flush semantics.

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_dev.c`
- Purpose: core device lifecycle for Komeda hardware discovery, DT parsing, sysfs/debugfs exposure, suspend/resume, and top-level `komeda_dev` creation/destruction.
- Important symbols/configuration: debugfs register dump, sysfs attrs `core_id`, `config_id`, `aclk_hz`; `komeda_parse_dt`; `komeda_dev_create/destroy`; `komeda_dev_resume/suspend`.
- Dependencies/integration: relies on chip-specific `komeda_identify_func` from OF match data, then calls chip `init_format_table`, `enum_resources`, and core `komeda_assemble_pipelines`.
- Risks/study notes: teardown ordering matters because this code mixes devm-managed resources with manual cleanup. One suspicious point is `komeda_dev_destroy` calling `clk_prepare_enable(mdev->aclk)` before tearing down, which is unusual and worth double-checking in runtime-power debugging.

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_dev.h`
- Purpose: central device-level types, event bit definitions, chip callback table, and public Komeda device API.
- Important symbols/configuration: `KOMEDA_EVENT_*`, `KOMEDA_ERR_*`, event masks, `struct komeda_chip_info`, `struct komeda_events`, `struct komeda_dev_funcs`, display-mode enum, `struct komeda_dev`.
- Dependencies/integration: shared by nearly all Komeda source files; `komeda_dev_funcs` is the core abstraction boundary between generic KMS logic and chip-specific backends like D71.
- Risks/study notes: event categorization also drives logging verbosity and error reporting policy. The `dpmode` model is small but important because it controls pipeline ownership and opmode transitions.

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_drv.c`
- Purpose: Linux platform-driver wrapper around Komeda device/KMS objects.
- Important symbols/configuration: `struct komeda_drv`, `komeda_platform_probe/remove/shutdown`, OF match table for `"arm,mali-d71"`, `"arm,mali-d32"`, `"armchina,linlon-d6"`, PM callbacks, `drm_module_platform_driver`.
- Dependencies/integration: creates `komeda_dev`, enables runtime PM, attaches KMS, and starts DRM client setup; delegates actual hardware logic to core files.
- Risks/study notes: probe/remove are straightforward, but PM behavior depends on whether runtime PM is enabled. This is the entry point to study when tracing module load/unload and compatible matching.

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_event.c`
- Purpose: stringify and rate-limit Komeda hardware event/error reporting.
- Important symbols/configuration: `komeda_sprintf`, `evt_str`, `is_new_frame`, `komeda_print_events`.
- Dependencies/integration: consumes `struct komeda_events` from IRQ handling and uses `mdev->err_verbosity` policy bits from `komeda_dev.h`.
- Risks/study notes: uses a function-local static `en_print` for coarse rate limiting, so behavior is global to the module instance rather than per-CRTC/per-device. Good file to inspect when logs seem missing or duplicated.

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_format_caps.c`
- Purpose: capability lookup and format/modifier filtering for Komeda layers.
- Important symbols/configuration: `komeda_get_format_caps`, `komeda_get_afbc_format_bpp`, `komeda_supported_modifiers`, `komeda_format_mod_supported`, `komeda_get_layer_fourcc_list`.
- Dependencies/integration: fed by chip-provided `komeda_format_caps_table` from D71 code; used by framebuffer creation and plane init/property validation.
- Risks/study notes: capability resolution returns the first matching table entry, so table ordering matters when a fourcc has both linear and AFBC forms.

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_format_caps.h`
- Purpose: declares Komeda format-capability structures, AFBC convenience macros, and exported helpers.
- Important symbols/configuration: `AFBC_*` modifier helpers, layer-type bits `KOMEDA_FMT_*`, AFBC alignment constants, `struct komeda_format_caps`, `struct komeda_format_caps_table`.
- Dependencies/integration: shared by chip format tables, framebuffer validation, and plane advertisement.
- Risks/study notes: this header defines the internal abstraction that lets chip code express DRM-visible format support without hardcoding policy in generic paths.

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_framebuffer.c`
- Purpose: Komeda framebuffer object creation and validation, including AFBC layout checks and DMA address calculation.
- Important symbols/configuration: `komeda_fb_create`, `komeda_fb_afbc_size_check`, `komeda_fb_none_afbc_size_check`, `komeda_fb_check_src_coords`, `komeda_fb_get_pixel_addr`, `komeda_fb_is_layer_supported`.
- Dependencies/integration: builds on DRM GEM DMA helpers, `komeda_format_caps`, and chip bus-width info from `komeda_dev`.
- Risks/study notes: AFBC validation is strict about alignment, header/body offset, and object size. Error cleanup must drop GEM refs correctly. This file is the main ABI guard between userspace framebuffer parameters and hardware expectations.

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_framebuffer.h`
- Purpose: extends `drm_framebuffer` with Komeda-specific AFBC and capability metadata.
- Important symbols/configuration: `struct komeda_fb` fields `format_caps`, `is_va`, `aligned_w`, `aligned_h`, `afbc_size`, `offset_payload`; exported creation/query helpers.
- Dependencies/integration: used by plane validation and D71 layer programming for address/crop setup.
- Risks/study notes: simple but central data carrier; the `is_va` flag is what lets later code decide whether to enable TBU-related bits.

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_kms.c`
- Purpose: DRM device/KMS assembly, atomic commit tail, IRQ hookup, dumb-buffer alignment, and global atomic checking.
- Important symbols/configuration: `komeda_gem_dma_dumb_create`, `komeda_kms_irq_handler`, `komeda_kms_commit_tail`, `komeda_kms_check`, `komeda_kms_attach/detach/shutdown`.
- Dependencies/integration: binds DRM core to `komeda_dev`, private objects, planes, CRTCs, writeback connectors, IRQs, and fbdev DMA helpers.
- Risks/study notes: `komeda_kms_check` deliberately adds all affected planes on each CRTC commit because resource assignment is recomputed globally. The custom `commit_tail` makes hardware-flip completion part of atomic sequencing.

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_kms.h`
- Purpose: KMS-facing object/type definitions for planes, CRTCs, writeback connectors, and Komeda-specific DRM state.
- Important symbols/configuration: `struct komeda_plane`, `komeda_plane_state`, `komeda_wb_connector`, `komeda_crtc`, `komeda_crtc_state`, `komeda_kms_dev`; helpers like `is_writeback_only`, `has_flip_h`.
- Dependencies/integration: included by most higher-level Komeda files; these types are the DRM-facing shells around lower-level pipeline components.
- Risks/study notes: `max_slave_zorder` and `slave_planes` are key to understanding cross-pipeline composition and z-order normalization.

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_pipeline.c`
- Purpose: generic pipeline/component registration, assembly, lookup, destruction, and register-dump traversal.
- Important symbols/configuration: `komeda_pipeline_add/destroy`, `komeda_component_add/destroy`, `komeda_pipeline_get_component`, `komeda_pipeline_get_slave`, `komeda_assemble_pipelines`, `komeda_pipeline_dump_register`.
- Dependencies/integration: creates the component graph discovered by D71 probing, then establishes supported input/output relationships used later by atomic state builders.
- Risks/study notes: component IDs are positional contracts across generic and D71 code. `komeda_pipeline_get_component_pos` is the routing table that maps logical IDs to structure slots and even cross-pipeline objects like compiz/improc.

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_pipeline.h`
- Purpose: main internal model for Komeda components, component state, pipeline state, data-flow config, and function contracts.
- Important symbols/configuration: component ID enum, masks like `KOMEDA_PIPELINE_LAYERS`, structs for every component/state type, `struct komeda_data_flow_cfg`, `struct komeda_pipeline_funcs`, many exported builder/update helpers.
- Dependencies/integration: this is the core internal API between pipeline-state construction, plane/CRTC atomic check code, and chip backends.
- Risks/study notes: understanding `komeda_component_state` input-tracking fields (`active_inputs`, `changed_active_inputs`, `affected_inputs`) is essential; they drive dirty update behavior and disable sequencing.

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_pipeline_state.c`
- Purpose: atomic state acquisition/binding plus the full generic data-flow builder for planes, scalers, splitters, mergers, compiz, improc, timing controller, and pipeline update/disable.
- Important symbols/configuration: `komeda_component_get_state_and_set_user`, `komeda_layer_validate`, `komeda_scaler_validate`, `komeda_split_data_flow`, `komeda_build_layer_data_flow`, `komeda_build_layer_split_data_flow`, `komeda_build_wb_data_flow`, `komeda_build_display_data_flow`, `komeda_pipeline_disable/update`.
- Dependencies/integration: sits between DRM atomic state and D71 register writers; consumes format/framebuffer/clock/color-management helpers and generic pipeline topology.
- Risks/study notes: this is the highest-value file for behavior study. It contains ownership arbitration, split-scaling math, resource claiming, and the exact order in which a DRM plane/CRTC state becomes component states.

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_plane.c`
- Purpose: DRM plane implementation and plane-to-layer data-flow admission.
- Important symbols/configuration: `komeda_plane_init_data_flow`, `komeda_plane_atomic_check`, `komeda_plane_format_mod_supported`, `komeda_plane_add`, `komeda_kms_add_planes`.
- Dependencies/integration: converts DRM plane state into `komeda_data_flow_cfg`, then calls generic layer/split builders in `komeda_pipeline_state.c`; advertises formats/modifiers from the device format table.
- Risks/study notes: z-order handling depends on prior normalization in KMS code. Rotation is simplified against format caps, so visible user rotation support is narrower than generic DRM unless the chip table permits it.

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_private_obj.c`
- Purpose: defines DRM private-object state lifecycle for every Komeda component type and for whole pipelines.
- Important symbols/configuration: per-type `atomic_create_state`, `atomic_duplicate_state`, `atomic_destroy_state`; `komeda_component_state_reset`; `komeda_kms_add_private_objs`; `komeda_kms_cleanup_private_objs`.
- Dependencies/integration: underpins the atomic state model used by `komeda_pipeline_state.c`; every component and pipeline is tracked as a DRM private object.
- Risks/study notes: duplicate-state handlers intentionally reset binding/input-activity fields while copying configuration payload, which is subtle but necessary for recomputing claims on each atomic check. This file explains why state reconstruction works without stale resource ownership leaking across commits.
