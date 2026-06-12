# Chunk Research: chunk_87f03f6056d8_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`
Line range: 37359-39673

## Scope

This chunk is a generated-style register bitfield mask header slice for AMD GC 10.1.0. It contains no functions, structs, enums, executable statements, or local include directives. Its API surface is the set of preprocessor constants that name register fields, their bit shifts, and their masks. Consumers include this header together with the matching offset/header files and use the constants to compose or extract 32-bit MMIO register values.

The chunk begins in the middle of `CGTS_SA0_WGP12_CU0_SIMD0_CTRL_REG`: the comment and early `SIMD0`/`SQ0` shift definitions are immediately before line 37359, while this range starts at `SQ0_LS_OVERRIDE__SHIFT` and continues through the masks for that register. The chunk ends after `GRBM_GFX_INDEX_SR_DATA__SE_BROADCAST_WRITES_MASK`; the next register group, `GRBM_GFX_CNTL_SR_SELECT`, starts just after the requested range.

## APIs and Register Groups

The exported API is a dense list of macros following the pattern:

- `<REGISTER>__<FIELD>__SHIFT`: the least-significant bit index for a field.
- `<REGISTER>__<FIELD>_MASK`: the bit mask for the field in the register value.

Main groups visible in this chunk:

- `CGTS_SA*_WGP12_CU*_..._CTRL_REG` at lines 37359-37725. These define clock/test status control fields for WGP12 across shader arrays `SA0` and `SA1`, compute units `CU0` and `CU1`, and per-CU control registers for `SIMD0`, `SIMD1`, `TATD`, and `TCP`. The fields expose per-block state bits and override controls such as `SIMD*`, `SQ*`, `SQC`, `LDS`, `TA`, `TD`, `TCPF`, and `TCPI`, with common `*_OVERRIDE`, `*_BUSY_OVERRIDE`, `*_LS_OVERRIDE`, and `*_SIMDBUSY_OVERRIDE` controls.
- `CGTT_*_CLK_CTRL` and related clock-gating controls at lines 37726-39457. These define fine-grained clock-gating and override controls for graphics pipeline blocks such as SPI, PC, BCI, VGT, IA, WD, GS/NGG, PA, SC, SQ/SQG, SX, TD, TA, TCPI/TCI, GDS, DB, CB, GL2C/GL2A, CP/CPF/CPC/RLC, RMI, TCPF, GCR, UTCL1, GCEA, CAC, GRBM, GL1C/GL1A, CHC/CHCG/CHA, GUS, and PH. Most share `ON_DELAY`, `OFF_HYSTERESIS`, stall override fields, soft override fields, and register/global override bits.
- `SQ_ALU_CLK_CTRL`, `SQ_TEX_CLK_CTRL`, and `SQ_LDS_CLK_CTRL` at lines 38225-38239. These expose `FORCE_WGP_ON_SA0` and `FORCE_WGP_ON_SA1` masks over the lower and upper 16 bits, allowing per-shader-array WGP force-on control.
- `addressBlock: gc_hypdec` starts at line 39460. This marks a new register block covering command processor and hypervisor decode related registers.
- CP microcode/RAM access fields at lines 39461-39493, including `CP_PFP_UCODE_ADDR/DATA`, `CP_ME_RAM_RADDR/WADDR/DATA`, `CP_CE_UCODE_ADDR/DATA`, and `CP_MEC_ME{1,2}_UCODE_ADDR/DATA`. These macros define address/data fields for firmware or RAM loading paths.
- CP instruction-cache base/control/op fields at lines 39494-39589 for `PFP`, `ME`, `CE`, and `CPC`. Base registers split address into low/high fields, control registers expose `VMID`, `ADDRESS_CLAMP`, `EXE_DISABLE`, and `CACHE_POLICY`, and op registers expose invalidate/prime/status bits.
- MES instruction/data memory, local aperture, and bounds fields at lines 39590-39654. These include `CP_MES_IC_*`, `CP_MES_MI*`, `CP_MES_DC_*`, `CP_MES_MD*`, `CP_MES_LOCAL_*`, `CP_MES_LOCAL_APERTURE`, and `CP_MES_*BOUND_*` masks.
- `GFX_PIPE_PRIORITY` and `GRBM_GFX_INDEX_SR_*` at lines 39655-39673. These define high-priority pipe selection and indexed GRBM state-restore selection/data fields, including instance, shader-array, shader-engine indexes, and broadcast-write bits.

## Control Flow

There is no runtime control flow in this range. At compile time, the C preprocessor makes these constants available to driver C files. Runtime behavior emerges only when consumers combine these constants with register access helpers, for example by shifting field values into place, masking field values out of MMIO reads, or setting override bits before writing registers.

The chunk's logical flow is register-table order, not execution order:

1. Finish the WGP12 `CGTS` per-CU control register definitions.
2. Define many graphics clock-gating and clock-test controls.
3. Switch to the `gc_hypdec` address block.
4. Define CP firmware/RAM, instruction-cache, MES memory, pipe priority, and GRBM indexed state fields.

## State Model

The macros describe hardware register state, but store no software state themselves.

- `CGTS_*` fields model per-WGP/per-CU hardware block state and override controls. The repeated bit layout indicates packed status/control fields for SIMD, SQ, SQC/LDS, TA/TD, and TCP sub-blocks.
- `CGTT_*` fields model clock-gating state knobs. `ON_DELAY` and `OFF_HYSTERESIS` fields tune gating timing; `SOFT_STALL_OVERRIDE*`, `SOFT_OVERRIDE*`, `CORE*_OVERRIDE`, `GRP*_OVERRIDE`, `REG_OVERRIDE`, and similarly named bits force or bypass automatic gating/stalling behavior for specific graphics units.
- `SQ_*_CLK_CTRL` fields model force-on masks for WGPs in `SA0` and `SA1`.
- CP/MES fields model firmware and command processor state: microcode addresses/data, ME RAM addressing/data, instruction-cache base addresses, cache operation bits, MES instruction/data/local memory windows, aperture selection, and memory bounds.
- `GRBM_GFX_INDEX_SR_DATA` fields model indexed addressing/broadcast behavior across instances, shader arrays, and shader engines.

## Dependencies and Consumers

This header depends on its generated naming contract and the matching register address/default headers for GC 10.1.0. The constants here are meaningful only when paired with corresponding `mm...` or `reg...` register address macros from sibling AMD ASIC register headers.

Known direct include sites for this full header include AMDGPU and AMDKFD GC 10-era code such as `gfx_v10_0.c`, `amdgpu_amdkfd_gfx_v10.c`, `kfd_mqd_manager_v10.c`, `kfd_packet_manager_v9.c`, `kfd_device_queue_manager_v10.c`, `gfxhub_v2_0.c`, `nv.c`, `sdma_v5_0.c`, and `mxgpu_nv.c`. This chunk does not itself reveal which of its specific macros are consumed in those files; many generated register masks may exist for completeness even when not referenced by the in-tree driver.

The macros also depend on standard bitfield usage discipline in consumers: field values must be shifted by the matching `__SHIFT`, constrained by the matching `_MASK`, and written only to hardware/register contexts where the named register exists for GC 10.1.0.

## Risks

- The chunk starts and ends on register-group boundaries only partially. `CGTS_SA0_WGP12_CU0_SIMD0_CTRL_REG` is incomplete at the beginning, and `GRBM_GFX_INDEX_SR_DATA` is complete but the adjacent GRBM groups continue after the chunk.
- Because this is a generated hardware contract, incorrect masks or shifts can silently program the wrong hardware bits. This is especially risky for clock-gating overrides, CP/MES memory windows, cache invalidation/priming controls, and GRBM broadcast-write fields.
- Many registers share very similar layouts with small differences. Copy/paste or generation errors would be hard to detect by visual inspection, particularly among `CGTT_*` groups and repeated CP cache-control groups.
- Several fields are named `RESERVED`, `UNUSED`, `SPARE`, or expose broad full-register masks. Consumers should avoid writing reserved/spare bits unless the hardware programming guide or generator output explicitly requires it.
- `_MASK` literals are suffixed with `L`; their exact signedness/width depends on C compilation model, although Linux builds normally handle these 32-bit register masks consistently. Consumers should still use unsigned register-value types when composing values.

## Unresolved Cross-Chunk References

- The preceding chunk is needed for the start of `CGTS_SA0_WGP12_CU0_SIMD0_CTRL_REG`, including its comment and early `SIMD0`/`SQ0` shift definitions before line 37359.
- Earlier chunks define the same `CGTS` pattern for WGPs and shader arrays before WGP12. Whole-file analysis should compare this chunk's WGP12 macros against adjacent WGP definitions to identify generation consistency or topology assumptions.
- The following chunk continues after `GRBM_GFX_INDEX_SR_DATA` with `GRBM_GFX_CNTL_SR_SELECT`, `GRBM_GFX_CNTL_SR_DATA`, and later register groups. The GRBM state-restore interface is therefore only partially visible here.
- Matching register offset/default headers are not in this chunk. To understand actual MMIO addresses, reset values, and register block layout, merge research must correlate these masks with the corresponding GC 10.1.0 offset/default files.
- Runtime use sites are outside this chunk. The merged report should connect these masks to AMDGPU/AMDKFD register programming paths, especially clock-gating setup, CP firmware loading/cache control, MES setup, and GRBM indexing.
