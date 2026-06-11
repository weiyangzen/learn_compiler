## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`

Partial view of an AMDGPU MMHUB 1.7 register bitfield header. This chunk contains `#define` constants for register field shifts and masks, ending the header with `#endif`. It is data-only C preprocessor ABI/register metadata, not executable logic.

Purpose:
- Provides symbolic bit positions and masks for MMHUB VM/MMU-related hardware registers.
- Lets driver code construct, update, or decode 32-bit register values without hard-coded literals.
- Visible scope covers VM context control, context disable bits, invalidate engines, page-table base/start/end addresses, SR-IOV virtual-function memory apertures, PCIe ATS controls, XGMI GPU IOV enables, shared PF/VF decode registers, and L1 TLB/system aperture controls.

Important symbols and configuration:
- `VM_CONTEXT11_CNTL` through `VM_CONTEXT15_CNTL` define repeated VM context control fields:
  - `ENABLE_CONTEXT`
  - `PAGE_TABLE_DEPTH`
  - `PAGE_TABLE_BLOCK_SIZE`
  - retry behavior for permission/invalid-page and other faults
  - interrupt/default handling for range, dummy page, PDE0, valid, read, write, and execute protection faults.
- `VM_CONTEXTS_DISABLE` has one disable bit per VM context `0..15`.
- `VM_INVALIDATE_ENG0..17_*` defines the invalidate engine interface:
  - `*_SEM` semaphore bit
  - `*_REQ` per-VMID invalidate request mask, flush type, L2/L1 invalidation controls, fault-status clear, and log request
  - `*_ACK` per-VMID acknowledgement plus semaphore
  - `*_ADDR_RANGE_LO32/HI32` logical page address range fields.
- `VM_CONTEXT0..15_PAGE_TABLE_BASE_ADDR_*`, `START_ADDR_*`, and `END_ADDR_*` expose per-context page-directory/page-number fields split into low/high 32-bit registers.
- `MC_VM_FB_SIZE_OFFSET_VF0..15` maps SR-IOV VF framebuffer size and offset fields.
- `MC_VM_MARC_*` defines four MARC base, relocation, enable/readonly, and length register fields.
- `VM_PCIE_ATS_CNTL` and `VM_PCIE_ATS_CNTL_VF_0..15` define ATS/ATC enable bits, with host control also exposing `STU`.
- `MC_SHARED_ACTIVE_FCN_ID`, `MC_SHARED_VIRT_RESET_REQ`, and `MC_VM_XGMI_GPUIOV_ENABLE` expose PF/VF selection, reset, and XGMI GPU IOV enable bits.
- PF/shared aperture and memory controls include `MC_VM_FB_OFFSET`, system aperture default address, steering, cacheable DRAM range/control, local HBM range/lock, low-power timing, XGMI LFB controls, APT controls, and host mapping.
- VC decode symbols include framebuffer/AGP locations, system aperture low/high logical addresses, and `MC_VM_MX_L1_TLB_CNTL` fields such as L1 TLB enable, system access mode, unmapped access, advanced driver model, memory type, and ATC enable.

Dependencies:
- No includes or type dependencies are visible in this chunk.
- The constants are intended to be consumed by C/C++ driver code using preprocessor macros, likely alongside companion register-offset headers.
- Values use `L` suffix integer literals, so consumers should account for C integer promotion and register-width expectations.

Integration role:
- This header is part of AMDGPU ASIC register metadata for MMHUB 1.7.
- It forms the contract between driver code and hardware register layout. Code that writes MMHUB VM, TLB, ATS, SR-IOV, XGMI, or invalidation registers relies on these masks/shifts being exact.
- Repeated per-engine/per-context definitions suggest generated hardware-description output rather than handwritten logic.

Risks:
- Any incorrect mask or shift can silently program the wrong hardware bit, causing VM faults, stale TLB entries, invalid page-table ranges, broken SR-IOV isolation, ATS misconfiguration, or GPU reset issues.
- Repetition across contexts, engines, and VFs increases copy/generation risk; one inconsistent suffix or mask would be difficult to catch by normal compilation.
- Some fields use full-width masks such as `0xFFFFFFFFL`; code must avoid shifting signed values or relying on narrower integer types.
- Register pairs split low/high address bits; consumers must preserve alignment and page-number semantics implied by masks such as `0xFFFFF000L`, `0x0000000FL`, and `0x0000001FL`.

Study notes:
- Treat this file as register ABI data, not driver behavior.
- Read symbols by pattern: `REGISTER__FIELD__SHIFT` gives bit offset, `REGISTER__FIELD_MASK` gives the packed mask.
- The invalidate-engine sequence is central: request bits select VMIDs and flush/invalidate levels, acknowledgement bits report completion, and address-range registers constrain invalidation scope.
- VM context control fields are uniform across visible contexts `11..15`, and page-table address fields are uniform across contexts `0..15`.
- The final `#endif` indicates this chunk is the end of a larger guarded header; earlier register blocks and the guard name are not visible here.
