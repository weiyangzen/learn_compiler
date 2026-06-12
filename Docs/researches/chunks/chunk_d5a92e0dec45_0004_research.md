# Chunk Research: chunk_d5a92e0dec45_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_0_0_sh_mask.h`  
Line range: 7301-7567

## Scope

This chunk is the terminal portion of an AMDGPU MMHUB 2.0.0 register shift/mask header. It exports C preprocessor constants for register bitfield shifts and masks, grouped by hardware address block comments. There are no functions, structs, runtime branches, or inline helpers in this range; the public surface is the set of `#define` names consumed by other driver code when composing or decoding MMHUB register values.

## APIs And Exports

The chunk defines bitfield metadata for several MMHUB/MMUTCL2 register groups:

- `MMVM_PCIE_ATS_CNTL_VF_2` through `MMVM_PCIE_ATS_CNTL_VF_31`: each virtual-function ATS control register exposes `ATC_ENABLE` at bit 31 with mask `0x80000000L`.
- `MMUTCL2_CGTT_CLK_CTRL`: clock-gating/timing fields for `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_OVERRIDE_EXTRA`, `MGLS_OVERRIDE`, `SOFT_STALL_OVERRIDE`, and `SOFT_OVERRIDE`.
- `MMMC_SHARED_ACTIVE_FCN_ID`: active function identity fields, including low-bit `VFID` and high-bit `VF`.
- `mmhub_mmutcl2_mmvmsharedpfdec` block fields: northbridge MMIO base/limit/control/arbitration, top-of-DRAM values, framebuffer offset, default system aperture physical page number, steering, virtualization reset requests, memory power timing, cacheable DRAM window, APT controls, and local HBM address window/lock fields.
- `mmhub_mmutcl2_mmvmsharedvcdec` block fields: framebuffer and AGP location windows, system aperture logical low/high bounds, and `MMMC_VM_MX_L1_TLB_CNTL` L1 TLB control flags/modes.
- `mmhub_mmutcl2_mmatcl2pfcntrdec` block fields: ATC L2 performance counter low/high result registers, including high-half counter and compare value.
- `mmhub_mmutcl2_mmatcl2pfcntldec` block fields: ATC L2 performance counter configuration for counters 0 and 1 plus result control triggers, selection, clear, enable-any, and stop-on-saturate bits.

The final line closes the header guard with `#endif`, so this chunk also marks the end of the header.

## Control Flow

There is no executable control flow. The only compile-time structure is comments grouping register definitions by address block and the closing preprocessor `#endif`. Downstream control flow is external: driver code will include this header and use the macros with register read/modify/write helpers, usually by shifting field values and applying masks.

## State And Data Model

The state represented here is hardware register layout, not in-memory driver state. Each register field is modeled as a pair of constants:

- `...__SHIFT` gives the least-significant bit position of the field.
- `..._MASK` gives the field mask in a 32-bit register value.

Notable modeled hardware state includes PCIe ATS enablement per VF, MMUTCL2 clock-gating overrides, active PF/VF identity, MMIO aperture settings, DRAM/framebuffer/system aperture address windows, virtualization reset request bits, HBM/cacheable DRAM ranges, L1 TLB behavior, and ATC L2 performance counter setup/results.

## Dependencies

This chunk depends on C preprocessor inclusion semantics and on naming conventions established elsewhere in the same generated AMD register headers. The macros here are useful only with corresponding register address definitions, register access helpers, and field assembly patterns outside this chunk. The address block comments imply alignment with MMHUB 2.0.0 hardware documentation and with companion files that define register offsets and possibly default values.

No local includes or external symbols are referenced directly inside the chunk. Consumers are expected to know which `mmMM...` register address macro pairs with each shift/mask macro.

## Risks

The largest risk is silent hardware programming error if any shift or mask is wrong, because these macros are compile-time constants with no validation in this header. Repeated VF definitions are mechanically uniform, which reduces complexity but makes copy/paste or generator mistakes hard to notice in review. Fields using high bits, such as `ATC_ENABLE`, `VF`, `PF`, and performance counter control bits, require callers to preserve unrelated bits during read/modify/write operations.

Several address fields use partial masks such as `0x00FFFFFFL`, `0x000FFFFFL`, `0x3FFFFFFFL`, or split LSB/MSB page-number registers. Callers must apply the same address granularity and split/register pairing expected by the hardware; this chunk does not document units or alignment. Performance counter control fields expose clear/enable/trigger bits, so misuse by consumers could reset counters or change measurement windows unexpectedly.

## Unresolved Cross-Chunk References

- The chunk begins at `MMVM_PCIE_ATS_CNTL_VF_2`; definitions for VF 0 or VF 1, and the register address macros for all VF ATS control registers, are outside this range.
- The header guard name and opening `#ifndef`/`#define` are outside this range; only the terminating `#endif` is visible.
- Companion offset/address definitions for these shift/mask macros are outside this chunk and are required to identify the actual MMIO register addresses.
- Any driver code that programs MMHUB apertures, ATS, TLB controls, virtual reset requests, or ATC performance counters is outside this chunk, so runtime sequencing and locking requirements cannot be verified here.
