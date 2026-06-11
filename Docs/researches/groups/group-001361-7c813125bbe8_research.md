## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/tonga_sdma_pkt_open.h`
Purpose: macro-only SDMA packet layout definition for Tonga-era AMD GPU DMA engines. It encodes opcodes, sub-opcodes, field masks/shifts, and per-packet dword layouts for command stream construction.

Important symbols/configuration: top-level `SDMA_OP_*` and `SDMA_SUBOP_*` select packet classes; each packet family then exposes `*_OFFSET`, `*_MASK`, `*_SHIFT`, and packing helpers like `SDMA_PKT_COPY_LINEAR_HEADER_OP(x)`. Covered packet types include linear/tiled copy, broadcast copy, subwindow copy, write, indirect, semaphore, fence, poll, atomic, timestamp, trap, nop, and more.

Dependencies/integration: standalone header, but intended to be consumed by SDMA ring/IB emit code elsewhere in amdgpu. The macros are ABI-critical because they describe firmware/hardware command encoding rather than internal software structures.

Risks: no type checking, lots of repeated patterns, and correctness depends entirely on callers using the right packet form and field width. Any wrong mask/shift or address-width misuse becomes malformed GPU command streams. The header also mixes many similar packet variants, so copy/paste mistakes are easy.

Study notes: treat this as a packet ISA map. Start from opcode/sub-opcode groupings, then read each packet in dword order using the `*_offset` values. The recurring “header/count/address/parameter” structure makes it easier to compare linear, tiled, and broadcast variants.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v12_0.c`
Purpose: UMC v12.0 RAS/ECC implementation for newer AMD memory controllers. It handles error counting, status classification, MCA-to-physical-address conversion, deferred error logging, bad-page retirement support, and ACA integration.

Important symbols/configuration: `get_umc_v12_0_reg_offset()` computes node/UMC/channel register addressing with cross-node offset support. Error classifiers are `umc_v12_0_is_deferred_error`, `umc_v12_0_is_uncorrectable_error`, and `umc_v12_0_is_correctable_error`. Address conversion centers on `umc_v12_0_convert_error_address()`, `umc_v12_0_get_retire_flip_bits()`, and `adev->umc.flip_bits`. `umc_v12_0_ras` wires the version into generic `amdgpu_umc_ras` callbacks. ACA path is implemented by `umc_v12_0_aca_bank_parser()` and `umc_v12_0_aca_info`.

Dependencies/integration: depends heavily on `amdgpu_ras`, `amdgpu_umc`, PSP RAS address translation (`psp_ras_query_address`), SMUIO socket/die helpers, generic channel iteration (`amdgpu_umc_loop_channels`), and ACA bank decoding/logging. It also consumes generated register offset and bitfield headers.

Integration role: this is the version-specific backend used by generic amdgpu RAS plumbing. It translates raw MCA/UMC state into counted CE/UE/DE events, retired page records, and persistent deferred-error bookkeeping.

Risks: the address-retirement logic is highly hardware-specific and branches on `num_umc`, NPS mode, HBM vs HBM3E, and IP version. Small mistakes in flip-bit tables, row-bit reconstruction, or die/socket decoding would corrupt bad-page retirement. The code also mixes live register reads with cached ACA/ECC logs, so ordering and clearing semantics matter.

Study notes: follow the control flow in three layers: classification (`*_is_*error`), channel iteration/query (`query_*count/address`), then deferred-error persistence (`update_ecc_status`, radix tree log, page retirement). The flip-bit setup is the key to understanding why one normalized MCA address may expand into multiple candidate physical pages.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v12_0.h`
Purpose: declarations and hardware constants for the UMC v12.0 backend.

Important symbols/configuration: register spacing constants (`UMC_V12_0_NODE_DIST`, `UMC_V12_0_INST_DIST`, `UMC_V12_0_CROSS_NODE_OFFSET`), CE counter thresholds/init values, channel/instance counts, bad-page fanout constants, physical-address bit positions (`UMC_V12_0_PA_*`), MCA row base bit, MCA hardware identity constants, and MCA IPID decoding macros (`MCA_IPID_2_*`).

Dependencies/integration: includes `soc15_common.h` and `amdgpu.h`; exports classifier prototypes and `extern struct amdgpu_umc_ras umc_v12_0_ras` for the core driver.

Risks: these constants are the contract the `.c` file relies on for decoding addresses and register topology. Any mismatch with silicon layout or generated register headers would silently skew RAS accounting.

Study notes: the most important parts are the PA bit positions and IPID decode macros, because those drive deferred error address reconstruction and source identification.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v6_0.c`
Purpose: minimal UMC v6.0 initialization hook.

Important symbols/configuration: `umc_v6_0_init_registers()` writes `0x1002` to a fixed 4x4 grid of register addresses using direct arithmetic. `umc_v6_0_funcs` exposes only `.init_registers`.

Dependencies/integration: depends only on `amdgpu.h` and the generic `amdgpu_umc_funcs` interface. No RAS or ECC path is present here.

Integration role: version-specific early register programming for a legacy UMC block.

Risks: magic-address arithmetic is opaque; without named register macros, portability and reviewability are weak. Any layout change would require manual adjustment.

Study notes: this file is intentionally tiny; compare it with later UMC versions to see how the driver evolved from basic init-only support to full RAS/ECC infrastructure.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v6_0.h`
Purpose: header for the v6.0 init-only UMC backend.

Important symbols/configuration: only exports `extern const struct amdgpu_umc_funcs umc_v6_0_funcs`.

Dependencies/integration: includes `soc15_common.h` and `amdgpu.h` so the core driver can bind this function table.

Risks: none beyond version selection; the header is only an interface declaration.

Study notes: this is the simplest UMC header in the set and helps delimit which functionality existed in v6.0 versus later RAS-capable versions.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v6_1.c`
Purpose: UMC v6.1/v6.1.2 RAS implementation for Vega20/Arcturus-class hardware, including ECC counter management and UE address retirement.

Important symbols/configuration: `umc_v6_1_channel_idx_tbl` maps `(umc_inst, ch_inst)` to channel indices. `umc_v6_1_enable_umc_index_mode()` and companions manage an RSMU-side UMC index mode. `get_umc_6_reg_offset()` computes register stride. `umc_v6_1_query_correctable_error_count()` reads per-chip CE counters and also inspects `MCUMC_STATUS` for SRAM CE. `umc_v6_1_query_error_address()` reconstructs retired pages from UMC error address plus channel index.

Dependencies/integration: uses `amdgpu_ras`, `amdgpu_umc`, generated `rsmu` and `umc` headers, DF cstate control on Arcturus, and generic `amdgpu_ras_block_hw_ops`. It branches on `adev->asic_type` to choose v6_1_1 vs v6_1_2 register sets.

Integration role: supplies the older-style RAS backend where register access is direct and address reconstruction is simpler than v12.0.

Risks: UMC index mode toggling and DF C-state gating are operationally important; missing restoration would affect later accesses. Channel-index mapping is table-driven and critical to bad-page retirement correctness. There is duplicated lower-chip/higher-chip logic that is easy to desynchronize.

Study notes: this file is a good reference for the “classic” amdgpu UMC pattern: disable index mode if needed, loop channels, read counters/status, clear counters, and reconstruct PA from channel-hashed UMC address pieces.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v6_1.h`
Purpose: constants and exports for the UMC v6.1 RAS backend.

Important symbols/configuration: channel width, channel/instance counts, total channel count, per-channel register offsets for VG20/Arcturus, CE counter thresholds/init, `extern struct amdgpu_umc_ras umc_v6_1_ras`, and exported `umc_v6_1_channel_idx_tbl`.

Dependencies/integration: included by users needing topology constants or the versioned function table.

Risks: channel table dimensions and offset constants must match the register and topology assumptions in `umc_v6_1.c`.

Study notes: pair this header with the `.c` file’s `get_umc_6_reg_offset()` and channel mapping logic.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v6_7.c`
Purpose: UMC v6.7 RAS backend with both live-register and cached ECC-info query paths, plus hashed channel address conversion.

Important symbols/configuration: `umc_v6_7_channel_idx_tbl_first/second` provide topology tables. `get_umc_v6_7_reg_offset()` remaps linear channel numbering into a non-linear register layout. `umc_v6_7_convert_error_address()` expands one normalized address into multiple retired physical pages by iterating `[C4:C2]` and toggling `R14`. `umc_v6_7_query_ras_poison_mode()` infers poison/fatal behavior from `UMCCH0_0_EccCtrl`.

Dependencies/integration: depends on `amdgpu_ras`, `amdgpu_umc`, generated UMC headers, `adev->df.hash_status` via header macros, and the generic `amdgpu_umc_loop_channels` iterator. It also consumes `ras->umc_ecc.ecc[]` for the ECC-info path.

Integration role: bridges hardware status into generic CE/UE counting and retired page generation for an architecture with channel-hash effects.

Risks: address conversion is subtle because it relies on hashed CH4 behavior and multiple possible column/row combinations. The file duplicates logic across “ecc_info” and live-register paths, which raises maintenance risk. Debug `dev_info` logging is verbose when errors occur.

Study notes: understand the header’s `SET_CHANNEL_HASH()` macro before reading the conversion function. The distinction between the ECC-info path and the direct register path is important: one consumes cached firmware/interrupt state, the other polls hardware.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v6_7.h`
Purpose: UMC v6.7 constants, channel-hash macros, and exports.

Important symbols/configuration: CE counter init constants, `UMC_V6_7_INST_DIST`, topology sizes, bad-page fanout constants, PA bit positions (`PA_CH4_BIT`, `PA_C2_BIT`, `PA_R14_BIT`), and the `CHANNEL_HASH`/`SET_CHANNEL_HASH` macros that fold DF hash-status bits into PA channel reconstruction.

Dependencies/integration: exposed to `umc_v6_7.c` and any caller needing address-conversion helpers or channel tables.

Risks: the hash macros directly reference `adev->df.hash_status`; callers must use them in scopes where `adev` exists. Macro evaluation side effects would be dangerous if nontrivial expressions were passed.

Study notes: this header contains the key architectural difference for v6.7: PA channel bits are reconstructed, not copied directly.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v8_10.c`
Purpose: UMC v8.10 RAS backend for swizzle-mode memory addressing, including error counting and normal-address-to-physical-address translation.

Important symbols/configuration: channel tables `umc_v8_10_channel_idx_tbl` and `_ext0`, `umc_v8_10_channelnum_map_colbit_table`, `get_umc_v8_10_reg_offset()`, `umc_v8_10_swizzle_mode_na_to_pa()`, and `umc_v8_10_convert_error_address()`. CE counting uses `MCUMC_STATUS`; poison mode is hardcoded true because control register access is unavailable.

Dependencies/integration: uses `amdgpu_ras`, `amdgpu_umc`, generated UMC headers, and generic channel iteration. The address mapping relies on macros from its header (`SWIZZLE_MODE_*`) plus total-channel calculations using `adev->gmc.num_umc` and `m_half_use`.

Integration role: version-specific backend for hardware where UE retirement depends on swizzle-mode mapping from normalized memory addresses to SoC physical addresses.

Risks: swizzle translation depends on matching total channel count to the lookup table in `umc_v8_10_get_col_bit()`. Unsupported channel counts return `U32_MAX` and fail conversion. CE counting differs between live and ECC-info paths: cached CE comes from `ce_count_lo_chip`, while live CE comes from MCA status only.

Study notes: read the header macros first, then the two-step conversion: clear/fill NA column bits, compute temporary address based on channel count/index, then rebuild physical address segments.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v8_10.h`
Purpose: constants and address-mapping macros for UMC v8.10.

Important symbols/configuration: small per-node topology (`CHANNEL_INSTANCE_NUM=2`, `UMC_INSTANCE_NUM=2`), dynamic `UMC_V8_10_TOTAL_CHANNEL_NUM(adev)`, CE counter init constants, NA column-bit constant `UMC_V8_10_NA_C5_BIT`, and the `SWIZZLE_MODE_*` macros used to rebuild physical addresses.

Dependencies/integration: consumed by `umc_v8_10.c`; exports both standard and `ext0` channel-index tables.

Risks: `UUMC_V8_10_CE_INT_THRESHOLD` appears to have an extra leading `U` in the macro name, though it is used consistently inside the header. The swizzle macros assume callers pass sane values and provide no validation.

Study notes: this header is mostly an address-mapping formula sheet; understanding its macros is necessary to follow UE page retirement in the `.c` file.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v8_14.c`
Purpose: lightweight UMC v8.14 RAS backend focused on CE/UE counter reads and initialization.

Important symbols/configuration: `get_umc_v8_14_reg_offset()` uses channel stride plus `UMC_V8_14_INST_DIST`. Error counts are read from `regUMCCH0_GeccErrCnt`, with CE and uncorrectable counts coming from separate fields in the same register. `umc_v8_14_ras_hw_ops` only exposes `.query_ras_error_count`.

Dependencies/integration: depends on `amdgpu_ras`, `amdgpu_umc`, and generated `umc_8_14_0_*` headers. Uses the generic channel iterator.

Integration role: a simpler per-version RAS implementation where counter registers already separate correctable and uncorrectable totals, so there is no address-retirement or MCA decode path in this file.

Risks: no error-address query path is defined here, so integration must rely on other mechanisms or accept count-only reporting. The code assumes the Gecc counter fields use the same init baseline for both CE and UE deltas.

Study notes: this is one of the cleanest UMC backends in the set; compare it with v12.0 to see how much complexity comes from deferred error handling and address retirement.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v8_14.h`
Purpose: topology/constants header for UMC v8.14.

Important symbols/configuration: per-node channel count, dynamic instance count via `adev->umc.node_inst_num`, total channel calculation, per-channel offset, instance stride, and CE counter init thresholds. Exports `umc_v8_14_ras`.

Dependencies/integration: supports the v8.14 `.c` backend and version dispatch in the wider UMC code.

Risks: the dynamic instance-count macro depends on `adev` state being initialized correctly; misuse before topology setup would skew channel iteration.

Study notes: unlike earlier headers, this one encodes node-instance count as the effective UMC instance count, reflecting changed topology representation.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v8_7.c`
Purpose: UMC v8.7 RAS backend with both live-register and cached ECC-info paths, plus direct UMC-address to retired-page conversion.

Important symbols/configuration: `umc_v8_7_channel_idx_tbl`, `get_umc_v8_7_reg_offset()`, `umc_v8_7_convert_error_address()` using `ADDR_OF_4KB_BLOCK/ADDR_OF_256B_BLOCK/OFFSET_IN_256B_BLOCK`, and CE/UE query helpers for both live and cached paths. Initialization and counter clearing operate on lower and higher chips via `GeccErrCntCsSel`.

Dependencies/integration: uses `amdgpu_ras`, `amdgpu_umc`, generated RSMU/UMC headers, `ras->umc_ecc.ecc[]`, and standard amdgpu RAS function-table wiring.

Integration role: version-specific backend for Sienna Cichlid-era hardware, sitting between older HBM-centric UMC designs and newer swizzle/deferred-error-heavy implementations.

Risks: TODO comments note missing DF C-state protection for the ECC-info path. Conversion logic assumes direct 4KB-block mapping and does not include the more exhaustive candidate-page enumeration seen in later versions. There is duplicated “querry”/“query” logic, including misspelled helper names, which hints at maintenance churn.

Study notes: this file is useful as a transitional model: it already has ECC-info support, but the address conversion is still comparatively simple and direct.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v8_7.h`
Purpose: constants and exports for UMC v8.7.

Important symbols/configuration: HBM channel width, 2-channel x 8-UMC topology, per-channel offset, CE counter init constants, and the exported `umc_v8_7_channel_idx_tbl`.

Dependencies/integration: supports the v8.7 backend’s topology and counter logic.

Risks: limited to declarations/constants; the important correctness dependency is that the channel-index table match the hardware’s address interleave scheme.

Study notes: this header is mostly topology metadata; pair it with `umc_v8_7_convert_error_address()` to see how channel indices feed retired-page reconstruction.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umsch_mm_v4_0.c`
Purpose: UMSCH-MM v4.0 firmware/bootstrap and scheduler command backend for multimedia engines (VCN/VPE). It loads microcode, configures the scheduler ring and doorbells, and emits scheduler API packets for resource setup and queue management.

Important symbols/configuration: `umsch_mm_v4_0_load_microcode()` is the central boot path, allocating ucode/data BOs, programming MES/VCN instruction/data bases, optionally powering ONO0 for VCN >= 4.0.5, and waiting for `regVCN_MES_MSTATUS_LO == 0xAAAAAAAA`. `umsch_mm_v4_0_aggregated_doorbell_init()` configures per-priority aggregated doorbells. `umsch_mm_v4_0_ring_start/stop()` program RB base/size and doorbell enable. Scheduler API emission happens through `umsch_mm_v4_0_set_hw_resources()`, `umsch_mm_v4_0_add_queue()`, and `umsch_mm_v4_0_remove_queue()` using `UMSCHAPI__*` packet unions and fence-based completion.

Dependencies/integration: depends on core amdgpu device/ring infrastructure, `amdgpu_umsch_mm` helpers for BO allocation, packet submission, fence querying, and PSP-assisted firmware load, plus generated VCN register headers and `umsch_mm_4_0_api_def.h` ABI structures. It also uses NBIO doorbell-range programming and VPE collaboration state.

Integration role: this is the concrete function-table implementation installed by `umsch_mm_v4_0_set_funcs()`, enabling a generic UMSCH-MM layer to operate against VCN 4.0 hardware.

Risks: firmware boot is register-order sensitive; any wrong base, mask, or reset bit prevents scheduler bring-up. The code mixes raw register programming with firmware-load-mode conditionals (`AMDGPU_FW_LOAD_PSP`), so both paths must stay in sync. Queue/resource packets are ABI-bound to firmware definitions; struct/layout drift would break scheduling. Power sequencing around `UVD_IPX_DLDO_*` is only enabled for newer VCN IPs.

Study notes: analyze this file in three phases: microcode boot, ring/doorbell setup, then command ABI submission. The fence-driven API status fields are the key pattern for all scheduler commands.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umsch_mm_v4_0.h`
Purpose: minimal header exporting the v4.0 UMSCH-MM function-table installer.

Important symbols/configuration: only `void umsch_mm_v4_0_set_funcs(struct amdgpu_umsch_mm *umsch);`.

Dependencies/integration: used by higher-level device init to bind the correct backend into `struct amdgpu_umsch_mm`.

Risks: none in isolation; correctness depends on callers invoking it for matching hardware/IP version.

Study notes: the header is intentionally tiny because the real interface is the `umsch->funcs` table populated in the `.c` file.
