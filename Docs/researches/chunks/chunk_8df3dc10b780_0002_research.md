# Chunk Research: chunk_8df3dc10b780_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_sh_mask.h`
Line range: 2369-4744

## Scope

This chunk is a middle slice of the generated MMHUB 1.0 shift/mask header. It is data-only C preprocessor content: no functions, structs, enums, inline helpers, or executable statements are defined here.

The range starts inside `DAGB1_RD_CNTL_MISC`, after that register's shift definitions and first mask definitions, and then covers the rest of the visible `DAGB1` read/write DAGB field definitions. At line 3380 it enters `addressBlock: mmhub_ea_mmeadec` and defines `MMEA0` DRAM, address-normalization/address-decode, and IO arbitration fields. The range ends inside `MMEA0_IO_WR_PRI_URGENCY_MASK`, after the mask definitions for `CID0_MASK` through `CID23_MASK`; `CID24_MASK` through `CID31_MASK` continue after the requested range.

## APIs And Data Defined

- The public surface is generated `#define` macros named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This chunk contains 2,174 `#define` directives: 1,089 shift constants and 1,085 mask constants. The imbalance is expected because both ends of the chunk cut through register field groups.
- Shift macros encode the bit offset for a field inside a 32-bit MMIO register. Mask macros encode the field's bit mask, usually with an `L` suffix.
- These macros are consumed by AMDGPU register-field helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, and register-table/golden-setting code that combines a register name, field name, shift, and mask through token pasting.
- Register offset constants are not defined in this file. They come from the matching `mmhub_1_0_offset.h`.

Major visible register families:

- `DAGB1_RD_CNTL_MISC` tail: mask constants for read-side pool/EA credits, legacy credit modes, and `UTCL2_CID`; shifts for this register are before the chunk.
- `DAGB1_RD_TLB_CREDIT` and read pending status registers: TLB0-TLB5 credit fields and 32-bit `BUSY` masks for read ask/go/global-send/TLB/OARB/OSD pending state.
- `DAGB1_WRCLI0` through `DAGB1_WRCLI15`: repeated write-client configuration fields for virtual channel, TLB credit checking, high/low urgency thresholds, max/min bandwidth, OSD limiter enable, and max outstanding requests.
- `DAGB1` write path control: `WR_CNTL`, `WR_GMI_CNTL`, address/output/data DAGB control, max burst, lazy timer, clock-gating/test controls, write VC0-VC7 controls, write miscellaneous credits, TLB/data/misc credit distribution, write pending status, and DBUS pending status.
- `DAGB1` global/debug/perf state: `DAGB_DLY`, `CNTL_MISC`, `CNTL_MISC2`, FIFO empty/full indicators, credit-full indicators, performance counter low/high registers, perf-counter configuration, result control, and reserve registers.
- `MMEA0_DRAM_*` arbitration: client-to-group maps for read/write clients, group-to-VC maps, lazy timers, CAM controls, page burst, priority age/queuing/fixed/urgency coefficients, and priority quantum thresholds.
- `MMEA0_ADDRNORM_*` and `MMEA0_ADDRDEC*`: normalized base/limit/offset/hole controls, bank and miscellaneous address-decode masks, DRAM address hash controls, harvest enable, base addresses for CS and secondary CS entries, address masks/config/selection, column selectors, and row-mask selectors for two address decoders.
- `MMEA0_IO_*` arbitration: IO client-to-group maps, combine flush controls, group burst, read/write priority age/queuing/fixed/urgency controls, and per-CID urgency mask fields.

## Control Flow

There is no runtime control flow in this chunk. It influences execution only through compile-time macro expansion in code that reads or writes MMHUB registers.

Typical consuming flow:

1. A MMHUB/DCE/GMC source includes `mmhub_1_0_offset.h` and `mmhub_1_0_sh_mask.h`.
2. Code reads a register through `RREG32_SOC15` or writes it through `WREG32_SOC15`, using the offset macro from `mmhub_1_0_offset.h`.
3. Field helper macros paste the symbolic register and field names into `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
4. The helper clears, shifts, masks, or extracts the field value before writing back or interpreting hardware state.

Incorrect constants in this chunk can redirect field updates within the correct register word rather than redirecting the whole MMIO address. That can still alter scheduling, arbitration, credit, clock-gating, address-decode, or performance-monitor behavior.

## State And Data Effects

- The chunk itself has no mutable program state and performs no reads or writes.
- Its macros describe hardware register layout for MMHUB 1.0 fields.
- Hardware state affected by consumers includes DAGB read/write credits, client scheduling, virtual-channel routing, outstanding request limits, write data/address buffering, clock-gating controls, pending/busy status, FIFO/credit fullness, performance counter configuration/results, MMEA DRAM and IO priority policy, address normalization, DRAM/GMI address decoding, chip-select mapping, row/column selection, address hashing, and urgency masking per client ID.
- Repeated `DAGB1_WRCLI*` and `DAGB1_WR_VC*` definitions encode per-client/per-virtual-channel state. A copy/paste or generation error in one instance can affect only a subset of MMHUB clients while leaving neighboring instances apparently valid.
- `MMEA0_ADDRDEC0_*` and `MMEA0_ADDRDEC1_*` are parallel address decoder sets; consumers must preserve the decoder number, CS pair, and secondary-CS suffix when mapping memory topology.

## Dependencies

- Matching register offsets are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_offset.h`.
- Default values for this IP version are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_default.h`.
- Direct include users visible in the tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/uvd_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/vce_v4_0.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce120/dce120_resource.c`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v9_0.c` includes the offset header and uses `mmDAGB1_WRCLI2` in MMHUB golden settings; the field definitions in this chunk describe how that register word is partitioned even when the golden-setting path writes a mask/value pair directly.
- Register access depends on SOC15/MMIO helper infrastructure such as `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC15_OFFSET`, and field helper macros from the broader AMDGPU headers.
- Related generated MMHUB versions, such as `mmhub_1_7_sh_mask.h`, `mmhub_1_8_sh_mask.h`, `mmhub_2_0_0_sh_mask.h`, and `mmhub_9_1_sh_mask.h`, contain similar field groups but are distinct ASIC contracts and should not be assumed numerically interchangeable.

## Risks And Invariants

- Numeric fidelity is the central invariant. A wrong shift or mask can preserve compilation while programming the wrong bits.
- The macro naming convention is API, not decoration. Token-pasting helpers depend on the exact register prefix, field spelling, and `__SHIFT` or `_MASK` suffix.
- Shift/mask pairs are expected for each field in the complete file, but this chunk has valid boundary exceptions: the opening `DAGB1_RD_CNTL_MISC` masks lack their local shifts, and the closing `MMEA0_IO_WR_PRI_URGENCY_MASK` shifts/masks are incomplete.
- Full-width status registers such as pending `BUSY`, FIFO empty/full, credit-full, perf-counter low/high, and reserve registers intentionally use `0xFFFFFFFFL` masks with shift zero. Validators should not flag these as suspicious merely because they cover the whole register.
- Repeated client and VC blocks must remain structurally identical where generated that way. An off-by-one instance name, e.g. `WRCLI10` versus `WRCLI11`, would compile but target the wrong symbolic client.
- Address-decode fields are topology-sensitive. Mistakes in bank/channel/CS/RM masks, row/column selectors, secondary-CS selectors, or hash controls can produce memory placement or interleave bugs that are difficult to diagnose from high-level VM code.
- Some later ASIC headers rename or extend similar fields. Cross-version porting must compare the exact MMHUB version rather than copying masks by visual similarity.

## Unresolved Cross-Chunk References

- Lines before 2369 contain the beginning of `DAGB1_RD_CNTL_MISC`, including the field shifts and earlier masks for `STOR_POOL_CREDIT` and `EA_POOL_CREDIT`.
- Lines after 4744 contain the remaining `MMEA0_IO_WR_PRI_URGENCY_MASK__CID24_MASK_MASK` through `CID31_MASK_MASK`, followed by IO priority quantum fields and the rest of the `MMEA0` block.
- The include guard, license, earlier `DAGB0`/`DAGB1` read-side definitions, later MMHUB blocks, and closing `#endif` are outside this chunk.
- Runtime behavior is implemented in MMHUB, GMC, display, UVD, VCE, and SOC15 helper code. This chunk only supplies the bitfield constants consumed by those paths.
- The authoritative register generator or hardware database is not present in the chunk, so the reason for field widths, reserved gaps, and duplicated repeated block shapes remains external.
