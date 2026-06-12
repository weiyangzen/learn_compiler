# Chunk Research: chunk_fc0874f12a47_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_sh_mask.h`
Line range: 9631-9790

## Scope

This chunk is a generated-style AMDGPU MMHUB 9.1 register bitfield header segment. It contains only C preprocessor `#define` constants for register field shifts and masks, grouped by hardware address-block comments. There are no functions, types, inline helpers, branches, loops, or runtime data structures in this range.

## APIs and Exposed Constants

The public surface is a set of macro constants consumed by driver code that composes, masks, or decodes MMHUB register values.

The chunk begins with two masks for a register whose earlier definitions are outside this range:

- `UTCL2_CGTT_CLK_CTRL__SOFT_STALL_OVERRIDE_MASK`
- `UTCL2_CGTT_CLK_CTRL__SOFT_OVERRIDE_MASK`

The `mmhub_utcl2_vmsharedpfdec` block defines fields for memory-controller and VM shared PF decode registers:

- `MC_VM_NB_MMIOBASE__MMIOBASE_{SHIFT,MASK}` and `MC_VM_NB_MMIOLIMIT__MMIOLIMIT_{SHIFT,MASK}` cover full 32-bit MMIO base/limit fields.
- `MC_VM_NB_PCI_CTRL__MMIOENABLE_{SHIFT,MASK}` exposes bit 23 for MMIO enable.
- `MC_VM_NB_PCI_ARB__VGA_HOLE_{SHIFT,MASK}` exposes bit 3 for VGA-hole handling.
- `MC_VM_NB_TOP_OF_DRAM_SLOT1__TOP_OF_DRAM_{SHIFT,MASK}` and `MC_VM_NB_LOWER_TOP_OF_DRAM2__LOWER_TOM2_{SHIFT,MASK}` expose upper address bits starting at bit 23.
- `MC_VM_NB_LOWER_TOP_OF_DRAM2__ENABLE_{SHIFT,MASK}` exposes bit 0.
- `MC_VM_NB_UPPER_TOP_OF_DRAM2__UPPER_TOM2_{SHIFT,MASK}` exposes a 12-bit upper TOM2 field.
- `MC_VM_FB_OFFSET__FB_OFFSET_{SHIFT,MASK}` exposes a 24-bit framebuffer offset field.
- `MC_VM_SYSTEM_APERTURE_DEFAULT_ADDR_{LSB,MSB}__PHYSICAL_PAGE_NUMBER_{LSB,MSB}_{SHIFT,MASK}` expose default system-aperture page-number pieces.
- `MC_VM_STEERING__DEFAULT_STEERING_{SHIFT,MASK}` exposes a 2-bit steering selector.
- `MC_SHARED_VIRT_RESET_REQ__VF_{SHIFT,MASK}` and `MC_SHARED_VIRT_RESET_REQ__PF_{SHIFT,MASK}` expose virtual-function and physical-function reset request bits.
- `MC_MEM_POWER_LS__LS_SETUP_{SHIFT,MASK}` and `MC_MEM_POWER_LS__LS_HOLD_{SHIFT,MASK}` expose low-power setup/hold timing fields.
- `MC_VM_CACHEABLE_DRAM_ADDRESS_{START,END}__ADDRESS_{SHIFT,MASK}` expose 20-bit cacheable DRAM range endpoints.
- `MC_VM_APT_CNTL__FORCE_MTYPE_UC_{SHIFT,MASK}` and `MC_VM_APT_CNTL__DIRECT_SYSTEM_EN_{SHIFT,MASK}` expose APT control flags.
- `MC_VM_LOCAL_HBM_ADDRESS_{START,END}__ADDRESS_{SHIFT,MASK}` and `MC_VM_LOCAL_HBM_ADDRESS_LOCK_CNTL__LOCK_{SHIFT,MASK}` expose local HBM aperture range and lock control fields.

The `mmhub_utcl2_vmsharedvcdec` block defines VM shared VC decode fields:

- `MC_VM_FB_LOCATION_{BASE,TOP}__FB_{BASE,TOP}_{SHIFT,MASK}` expose 24-bit framebuffer location bounds.
- `MC_VM_AGP_{TOP,BOT,BASE}__AGP_{TOP,BOT,BASE}_{SHIFT,MASK}` expose 24-bit AGP aperture bounds.
- `MC_VM_SYSTEM_APERTURE_{LOW,HIGH}_ADDR__LOGICAL_ADDR_{SHIFT,MASK}` expose 30-bit system-aperture logical address bounds.
- `MC_VM_MX_L1_TLB_CNTL__*_{SHIFT,MASK}` exposes L1 TLB enable, system access mode, unmapped-access policy, advanced driver model enable, ECO bits, memory type, and ATC enable fields.

The `mmhub_utcl2_atcl2pfcntrdec` block defines ATC L2 performance counter readback fields:

- `ATC_L2_PERFCOUNTER_LO__COUNTER_LO_{SHIFT,MASK}` exposes the low 32 bits.
- `ATC_L2_PERFCOUNTER_HI__COUNTER_HI_{SHIFT,MASK}` exposes low 16 bits of the high register.
- `ATC_L2_PERFCOUNTER_HI__COMPARE_VALUE_{SHIFT,MASK}` exposes the upper 16-bit compare value.

The `mmhub_utcl2_atcl2pfcntldec` block defines ATC L2 performance counter control fields:

- `ATC_L2_PERFCOUNTER0_CFG__*_{SHIFT,MASK}` and `ATC_L2_PERFCOUNTER1_CFG__*_{SHIFT,MASK}` define identical selector range, mode, enable, and clear fields for counters 0 and 1.
- `ATC_L2_PERFCOUNTER_RSLT_CNTL__*_{SHIFT,MASK}` defines result-control fields for counter selection, start/stop triggers, enable-any, clear-all, and stop-all-on-saturate behavior.

## Control Flow

There is no executable control flow. The only preprocessor control token in this range is the final `#endif` at line 9790, which closes a conditional or include guard opened before this chunk.

## State and Data Model

This chunk models hardware register layout as compile-time constants. The state represented is external hardware state in MMHUB/UTCL2/ATC registers, not software-owned variables.

Each register field generally has a `__SHIFT` macro for the bit offset and a `__MASK` macro for the positioned bitmask. Downstream code is expected to use these pairs when constructing or extracting register values. Multi-bit fields include full-width masks such as `0xFFFFFFFFL`, address masks such as `0x00FFFFFFL` or `0x3FFFFFFFL`, and narrow control-bit masks such as `0x00000001L`.

## Dependencies

The chunk depends on the naming and register-address macros defined elsewhere in the AMDGPU ASIC register headers. This file provides field masks only; register offsets and instance addressing are expected to come from companion headers such as the matching `mmhub_9_1_offset.h` or earlier/later regions of the same generated header set.

Consumers depend on these macro names being stable and aligned with the hardware specification. Any mismatch between `_SHIFT` and `_MASK` values would propagate into register writes and reads without type checking.

## Risks

The primary risk is silent hardware misconfiguration if generated constants are wrong or paired with the wrong register offset. Since these are raw macros, the compiler cannot validate that a field mask belongs to the register being accessed.

Several fields encode memory aperture, framebuffer, DRAM, HBM, and virtual-reset behavior. Incorrect use in callers could affect GPU memory visibility, address translation, virtualization reset signaling, or performance-counter configuration.

The `L` suffix makes the constants C long literals. On supported kernel builds this is conventional, but consumers should still avoid assumptions about signed arithmetic and should use unsigned register-value types where practical.

## Unresolved Cross-Chunk References

Lines 9631-9632 continue the `UTCL2_CGTT_CLK_CTRL` field list from the preceding chunk; the corresponding register comment and shift definitions are not visible here.

Line 9790 closes a preprocessor conditional opened before this chunk, likely the file include guard. The opening `#ifndef`/`#define` pair is outside this range.

No direct consumers of these macros are visible in this chunk. Driver code that programs MMHUB VM apertures, L1 TLB control, virtualization reset requests, or ATC L2 performance counters must be inspected in other files to establish runtime behavior.
