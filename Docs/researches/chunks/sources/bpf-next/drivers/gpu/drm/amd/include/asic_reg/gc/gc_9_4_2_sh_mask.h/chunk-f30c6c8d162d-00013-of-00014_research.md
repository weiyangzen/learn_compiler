## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`

This chunk is a generated-style AMD GPU ASIC register bitfield header for the GC 9.4.2 block. It contains only C preprocessor constants: `*_SHIFT` bit offsets and `*_MASK` values used to encode/decode hardware register fields. The chunk starts mid-definition and ends mid-definition, so this is a partial view.

Important visible register groups:

- `VM_L2_*`: VM L2 routing/class, reserved client IDs, parity controls, clock-gating controls, busy controls, ECC index/control/status, and EDC configuration.
- `MC_VM_L2_PERFCOUNTER*`: performance counter configuration/result fields, including selector ranges, mode, enable, clear, start/stop triggers, saturation behavior, and low/high counter result fields.
- `VM_CONTEXT0_CNTL` through `VM_CONTEXT15_CNTL`: repeated per-VMID context control fields for enabling contexts, page table depth/block size, retry behavior, and protection-fault interrupt/default handling for range, dummy page, PDE0, valid/read/write/execute faults.
- `VM_CONTEXTS_DISABLE`: per-context disable bits for contexts 0-15.
- `VM_INVALIDATE_ENG0` through `VM_INVALIDATE_ENG17`: semaphore, request, acknowledge, and address-range field definitions for VM/TLB invalidation engines. Request fields include per-VMID invalidate bits, flush type, L2/L1 invalidation selectors, protection fault status clearing, and request logging.
- `VM_CONTEXT*_PAGE_TABLE_*`: per-context page table base/start/end address low/high fields. Base address fields are full 32-bit halves; logical page start/end high fields expose only low 4 bits in the high register.
- `MC_VM_FB_SIZE_OFFSET_VF0` through `VF15`: per-virtual-function framebuffer size/offset fields.
- `MC_VM_MARC_*`: MARC base, relocation, length, enable, and readonly field masks for four regions.
- `VM_PCIE_ATS_CNTL` and `VM_PCIE_ATS_CNTL_VF_*`: PCIe ATS/STU and ATC enable fields, including per-VF ATC enable.
- `MC_SHARED_ACTIVE_FCN_ID`, `MC_VM_XGMI_GPUIOV_ENABLE`, `MC_SHARED_VIRT_RESET_REQ`: virtualization, VF/PF, and XGMI GPU IOV control masks.
- `MC_VM_*_APERTURE`, `MC_VM_*_HBM_*`, `MC_VM_FB_LOCATION_*`, `MC_VM_AGP_*`, `MC_VM_MX_L1_TLB_CNTL`: memory aperture, framebuffer, AGP, local HBM, host mapping, and L1 TLB control fields.
- `GC_CAC_*`: clock/activity counter control, override, weighting, and accumulator field masks for many graphics sub-blocks such as `CB`, `CP`, `DB`, `GDS`, `LDS`, `SPI`, `SQ`, `TCC`, `TCP`, `TD`, and `VGT`.

Dependencies are purely textual: consumers include this header to get symbolic masks/shifts for MMIO register programming. No functions, structs, includes, or runtime logic are visible in this chunk. It likely pairs with separate register-address definitions, but those are not shown here.

Integration role: this is hardware ABI glue for the AMD DRM driver. Driver code can build register values by shifting field values by `__SHIFT` and masking with `__MASK`, or can decode MMIO reads using the same constants. Because these constants describe real hardware bit layouts, they are effectively part of the driver-to-GPU contract.

Risks:

- Any incorrect mask/shift silently programs the wrong hardware bits.
- The repeated per-context, per-engine, and per-VF blocks are easy to mechanically mis-edit; this file should be treated as generated or source-of-truth-derived.
- Some fields occupy high bits such as `0x80000000L`; callers must use unsigned-width-safe operations.
- The chunk begins and ends mid-file, so completeness cannot be verified from this view.

Study notes: learn the naming convention first: `REGISTER__FIELD__SHIFT` gives the low bit, and `REGISTER__FIELD_MASK` gives the positioned bitmask. Repeated blocks usually share identical layout across indices, so compare one representative block before reading all copies. This chunk is most relevant when studying AMDGPU VM setup, TLB invalidation, SR-IOV/VF memory partitioning, ATS/ATC behavior, ECC/error injection, and graphics activity/power counter programming.
