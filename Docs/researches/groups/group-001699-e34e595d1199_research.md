## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_cr_defs_client.h`
- Purpose: client-facing register definition header for selected Rogue GPU control registers used by tiling, anti-aliasing, screen sizing, and macrotile setup.
- Important symbols: `ROGUE_CR_TE_AA` encodes MSAA mode bits (`Y2`, `Y`, `X`, `X2`) with detailed comments tying valid combinations to ISP samples-per-pixel; `ROGUE_CR_TE_MTILE1/2` define X/Y macrotile boundaries; `ROGUE_CR_TE_SCREEN`, `ROGUE_CR_PPP_SCREEN`, and `ROGUE_CR_ISP_MTILE_SIZE` define tile/pixel screen limits and macrotile size fields.
- Dependencies/integration: pure macro header, no includes; intended to be consumed by driver code that programs these GPU registers and by higher-level FW interface structs that carry corresponding register values.
- Risks/study notes: comments describe hardware-valid AA combinations, including unsupported XE cases; field macros are mixed style (`U`, `ull`, raw hex), so consumers must use correct register width and masking discipline.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_defs.h`
- Purpose: shared Rogue-wide constants and helper macros layered on top of the broader core register definition set from `pvr_rogue_cr_defs.h`.
- Important symbols: firmware/OS/thread constants (`ROGUE_FW_MAX_NUM_OS`, host/guest OS IDs), clock/reset presets (`ROGUE_CR_CLK_CTRL*_ALL_*`, `ROGUE_S7_SOFT_RESET_*`), MMU page sizing/alignment macros, unit-count helpers (`ROGUE_REQ_NUM_DUSTS/PHANTOMS/...`), CAT base address calculators, and hardware sizing limits for shared/local registers.
- Dependencies/integration: depends on `pvr_rogue_cr_defs.h` for register masks/offsets and `linux/bits.h` for `BIT`; this file provides the numeric policy used by FWIF structures and low-level GPU init/reset logic.
- Risks/study notes: many macros encode hardware topology assumptions directly, especially cluster-to-unit rounding and page alignments; anything changing BVNC-specific topology or reset sequencing must stay consistent with the referenced CR bit definitions.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif.h`
- Purpose: main host/firmware ABI header for Rogue, defining log masks, shared control/state structs, command packets, fault/HWR records, runtime config, GPU-util accounting, HWRT/freelist state, and compatibility/versioning data.
- Important symbols: `struct rogue_fwif_sysdata`, `rogue_fwif_osdata`, `rogue_fwif_fwcommoncontext`, `rogue_fwif_kccb_cmd`, `rogue_fwif_fwccb_cmd`, `rogue_fwif_compchecks`, `rogue_fwif_sysinit`, `rogue_fwif_runtime_cfg`, `rogue_fwif_hwrtdata`, plus large enum/bitfield sets for HWR state, init flags, power requests, cleanup types, and command opcodes. `ROGUE_CMD_MAGIC_DWORD` is the corruption/forward-compat marker embedded into command IDs.
- Dependencies/integration: includes `pvr_rogue_defs.h`, `pvr_rogue_fwif_common.h`, and `pvr_rogue_fwif_shared.h`; ends by including `pvr_rogue_fwif_check.h`, so layout assertions are coupled directly to the ABI definitions. This is the central contract between kernel driver and FW.
- Integration role: bridges submission (`kCCB`, `fwCCB`, client CCB headers), diagnostics (trace/HWR/fault info), power/DVFS control, render/compute context bookkeeping, and runtime telemetry into shared memory layouts the FW consumes directly.
- Risks/study notes: structure packing/alignment is critical, especially flexible-array and `aligned_u64` usage; many fields are explicitly “Compatibility and other flags,” implying extension points that must preserve offsets. Several comments describe runtime-sized trailing data or firmware build-option conditionals, so any edit here must be cross-checked against the companion offset-check header and actual FW implementation expectations.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif_check.h`
- Purpose: compile-time ABI verifier for `pvr_rogue_fwif.h`, asserting exact struct offsets and total sizes.
- Important symbols: `OFFSET_CHECK` and `SIZE_CHECK` wrappers around `static_assert(offsetof(...))`; checks cover nearly every FW-visible structure, from trace buffers through HWR logs, command packets, runtime config, sysinit data, freelists, and HWRT data.
- Dependencies/integration: includes `linux/build_bug.h`; meant to be included after all FWIF struct definitions so the compiler enforces host/FW binary layout compatibility.
- Risks/study notes: this file turns layout drift into build failure, which is good, but it also means any intentional ABI change requires synchronized updates here and in firmware. It is a map of the ABI’s most sensitive offsets and worth reading alongside the main header when studying data flow.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif_client.h`
- Purpose: client-side command/register payload definitions for geometry, fragment, compute, and transfer workloads, plus high-level command flags and PM freelist sizing.
- Important symbols: DM flag macros (`ROGUE_GEOM_FLAGS_*`, `ROGUE_FRAG_FLAGS_*`, `ROGUE_COMPUTE_FLAG_*`, `ROGUE_TRANSFER_FLAGS_SINGLE_CORE`); per-DM register blocks (`rogue_fwif_geom_regs`, `frag_regs`, `compute_regs`, `transfer_regs`); command structs (`rogue_fwif_cmd_geom/frag/compute/transfer`).
- Dependencies/integration: includes `pvr_rogue_fwif_shared.h`; geometry/fragment commands begin with shared kernel-patchable prefixes (`rogue_fwif_cmd_geom_frag_shared`), while compute/transfer use `rogue_fwif_cmd_common`. Ends with inclusion of the client layout checker header.
- Integration role: defines the payload format userspace or upper driver layers submit for per-job execution, with comments marking feature/BRN-conditional fields that are only meaningful on certain cores.
- Risks/study notes: many fields are conditionally used by feature/BRN presence but structurally always present, so producers must know which values are valid for a given GPU. The “shared block must be first” rule is a key ABI constraint for kernel-side patching of FW addresses.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif_client_check.h`
- Purpose: compile-time layout verifier for the client command/register structs defined in `pvr_rogue_fwif_client.h`.
- Important symbols: `OFFSET_CHECK`/`SIZE_CHECK` assertions for all register blocks and DM command structs, including exact offsets for arrays like `pbe_word` and optional BRN-related fields.
- Dependencies/integration: included from the client header after struct definitions; depends on `linux/build_bug.h`.
- Risks/study notes: this file shows which parts of the client submission ABI are frozen. Large structs like `rogue_fwif_frag_regs` have dense fixed layout, so even small type or alignment changes will break compatibility immediately.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif_common.h`
- Purpose: small common FWIF utility header for alignment rules, DM numbering, GPU util states, and a register-programmer write cap.
- Important symbols: `PVR_FW_ALIGNMENT_LSB`, `PVR_FW_STRUCT_SIZE_ASSERT`, DM IDs (`PVR_FWIF_DM_GP` through `PVR_FWIF_DM_GEOM4`), `PVR_FWIF_DM_MAX`, GPU util state constants, and `PVR_MAX_NUM_REGISTER_PROGRAMMER_WRITES`.
- Dependencies/integration: only includes `linux/build_bug.h`; consumed broadly by FWIF headers to keep shared numbering and alignment checks consistent.
- Risks/study notes: DM numbering includes aliasing of `PVR_FWIF_DM_2D` and `PVR_FWIF_DM_TDM` to the same value based on hardware feature presence, so readers need to interpret DM 1 in feature context.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif_dev_info.h`
- Purpose: enumerates firmware-visible BRN, ERN, and feature indices.
- Important symbols: three anonymous enums listing `PVR_FW_HAS_BRN_*`, `PVR_FW_HAS_ERN_*`, and `PVR_FW_HAS_FEATURE_*`, each ending with a `*_MAX` sentinel.
- Dependencies/integration: standalone manifest of index positions, likely used as array/bitset selectors elsewhere rather than as masks here.
- Risks/study notes: ordering is the ABI here; inserting/reordering values would change index semantics. Feature names expose what capability branches the rest of the FWIF/client headers are designed around.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif_resetframework.h`
- Purpose: defines a minimal FW reset-framework command/register payload, focused on CDM restart state.
- Important symbols: `struct rogue_fwif_rf_registers` with mutually exclusive CDM base fields plus queue/cursor registers, `struct rogue_fwif_rf_cmd`, and `ROGUE_FWIF_RF_CMD_SIZE`.
- Dependencies/integration: includes `pvr_rogue_fwif_shared.h`; likely referenced via `rf_cmd_addr` in `rogue_fwif_fwcommoncontext`.
- Risks/study notes: comment “THIS MUST BE THE LAST MEMBER” signals the struct may be copied/sized dynamically. The union between `cdm_cb_base` and `cdm_ctrl_stream_base` suggests feature-dependent encoding.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif_sf.h`
- Purpose: static firmware string-format catalog for trace/log decoding, plus the encoding scheme for string-format IDs.
- Important symbols: `enum rogue_fw_log_sfgroups`, `ROGUE_FW_LOG_CREATESFID`, `ROGUE_FW_LOG_VALIDID`, group/param extraction macros, and the very large `stid_fmts[]` table mapping IDs to printf-style messages across main/MTS/cleanup/CSW/BIF/PM/RPM/RTD/SPM/POW/HWR/HWP/DMA/DBG groups.
- Dependencies/integration: standalone except for standard types; this is host-side decode metadata for FW trace packets whose IDs embed group and parameter count.
- Risks/study notes: the file explicitly forbids rearranging or deleting entries because compatibility depends on stable IDs. The table is effectively part of the trace ABI; additions are safer than edits. It is also a useful behavioral index for understanding firmware subsystems and expected fault modes.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif_shared.h`
- Purpose: shared ABI definitions used by both client and firmware headers, covering basic address/UFO/cleanup structs, shared command prefixes, CCB control, static context-switch register snapshots, PR-buffer state, and context reset reasons.
- Important symbols: `rogue_fwif_dma_addr`, `rogue_fwif_ufo`, `rogue_fwif_cleanup_ctl`, `rogue_fwif_cmd_common`, `rogue_fwif_cmd_geom_frag_shared`, `rogue_fwif_cccb_ctl`, `rogue_fwif_geom_registers_caswitch`, `rogue_fwif_static_rendercontext_state`, `rogue_fwif_static_computecontext_state`, `rogue_fwif_prbuffer`, and `enum rogue_context_reset_reason`.
- Dependencies/integration: includes `pvr_rogue_fwif_shared_check.h` at the end; this header is the lowest common layer consumed by both `pvr_rogue_fwif.h` and `pvr_rogue_fwif_client.h`.
- Integration role: provides the fixed shared-memory primitives and prefixes that allow kernel, userspace, and FW to exchange command data while still letting the kernel patch FW addresses into otherwise client-originated payloads.
- Risks/study notes: several constants cap submission shape (`ROGUE_FWIF_CCB_CMD_MAX_UFOS`, `ROGUE_FWIF_DM_INDEPENDENT_KICK_CMD_SIZE`); the split between shared prefix and GPU-specific body is important to understand command marshaling.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif_shared_check.h`
- Purpose: compile-time offset/size validation for the shared FWIF base structs.
- Important symbols: assertions for DMA/UFO/cleanup structs, `rogue_fwif_cccb_ctl`, context-switch register snapshots, static render/compute context state, and the shared geometry/fragment command prefix.
- Dependencies/integration: included from `pvr_rogue_fwif_shared.h`; uses `linux/build_bug.h`.
- Risks/study notes: this header confirms that even the smallest shared structures are ABI-fixed. It is the quickest way to see which shared prefixes the rest of the stack relies on byte-for-byte.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif_stream.h`
- Purpose: documents and defines the “stream” submission extension-header format used to carry BRN/ERN-dependent command parameters alongside a fixed main stream.
- Important symbols: extension-header bit layout macros (`PVR_STREAM_EXTHDR_TYPE_SHIFT/MASK`, continuation/data masks), header type IDs for geometry/fragment/compute, and valid-bit definitions like `PVR_STREAM_EXTHDR_GEOM0_BRN49927`.
- Dependencies/integration: standalone macro header; serves as encoding metadata for parsers/builders of streamed command payloads.
- Risks/study notes: the header comments are the main value here, especially alignment and override semantics when parameters appear in both main and extension streams. The current “VALID” masks are selective; e.g. `FRAG0_VALID` includes only `BRN49927`, not every defined bit, so producers/validators must not assume all declared bits are currently accepted.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_heap_config.h`
- Purpose: defines the Rogue device virtual-address heap layout used in application memory contexts, with explicit reserved/free regions and named heap bases/sizes.
- Important symbols: heap constants such as `ROGUE_GENERAL_HEAP_BASE/SIZE`, `ROGUE_PDSCODEDATA_HEAP_*`, `ROGUE_RGNHDR_HEAP_*`, `ROGUE_USCCODE_HEAP_*`, `ROGUE_FW_HEAP_BASE`, `ROGUE_TRANSFER_FRAG_HEAP_*`, and `ROGUE_VISTEST_HEAP_*`.
- Dependencies/integration: depends only on `linux/sizes.h`; comments note that some heap bases are programmed into global GPU registers and therefore must stay globally consistent across client configurations.
- Risks/study notes: layout choices encode hardware/quirk constraints, especially the BRN63142 region-header placement near the top of a 16 GiB-aligned range. The comments are part of the spec; incorrect overlap or misalignment would be catastrophic for VM setup.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_meta.h`
- Purpose: META firmware-processor support header covering register definitions, core-register access macros, META loader record formats, segmented MMU setup, bootloader defaults, stack/coremem layout, and META compatibility constants.
- Important symbols: register address macros (`META_CR_*`), core-register access composition (`META_CR_CORE_REG`, `SP_ACCESS`, `PC_ACCESS`), loader structs (`rogue_meta_ldr_*`) and command/config enums, segment MMU macros (`ROGUE_FW_SEGMMU_*`), bootloader addresses/limits, coremem address helpers, and processor ID/version constants.
- Dependencies/integration: includes `linux/bits.h` and `linux/types.h`; this header is the low-level bridge between the GPU driver and the META FW CPU/MMU/boot process.
- Risks/study notes: one macro appears suspicious in the visible text, `META_CR_PERF_COUNT_THR_1 (0x2 << META_CR_PERF_COUNT_THR_1)`, which self-references rather than shifting by `..._THR_SHIFT`; if copied literally, that merits scrutiny. More broadly, many constants are hardware encoding values rather than abstractions, so consumers must preserve exact bit semantics.
