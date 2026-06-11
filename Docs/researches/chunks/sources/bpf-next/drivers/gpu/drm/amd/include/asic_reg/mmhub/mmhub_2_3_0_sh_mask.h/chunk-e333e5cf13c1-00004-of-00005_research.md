## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_sh_mask.h`

This chunk is a partial view of an AMDGPU MMHUB 2.3.0 register bitfield mask header. It contains only C preprocessor constants: `*_SHIFT` values and `*_MASK` values for MMVM/MMHUB, MMUTCL2, ATC L2, IOMMU, PCIe ATS, virtual function, page-table, fault, cache, and performance-counter registers. There are no functions, structs, includes, or executable logic visible here.

Important symbol groups:

- `MMVM_L2_PROTECTION_FAULT_*`: controls and decodes L2 VM protection fault behavior, status, faulting logical address, default physical address, retry/interrupt policy, no-retry/retry crash bits, client IDs, VMID/VFID, read/write/atomic flags, and permission/mapping fault details.
- `MMVM_CONTEXT0_CNTL` through `MMVM_CONTEXT15_CNTL`: repeated per-context VM controls for enabling a context, page-table depth/block size, retry behavior, and interrupt/default handling for range, dummy-page, PDE0, valid, read, write, execute, and secure protection faults.
- `MMVM_CONTEXTS_DISABLE`: one-bit disable masks for contexts 0-15.
- `MMVM_L2_*`: L2 cache, clock gating, parity, IH logging, bank reservation, PTE cache dump, GCR, fragment-size, group real-time class, and transaction-limit fields.
- `MMMC_VM_L2_PERFCOUNTER*_CFG`, `MMUTCL2_PERFCOUNTER*_CFG`, `MM_ATC_L2_PERFCOUNTER*_CFG`: performance counter selector, selector end, mode, enable, and clear fields. Result-control registers add counter select, start/stop trigger, enable-any, clear-all, and stop-on-saturate fields.
- `*_PERFCOUNTER_LO/HI`: low/high counter fields, with high registers also containing `COMPARE_VALUE` in the upper 16 bits.
- `MMMC_VM_FB_SIZE_OFFSET_VF0` through `VF31`: per-virtual-function framebuffer size and offset fields, split into lower and upper 16-bit halves.
- `MMVM_PCIE_ATS_CNTL` and `MMVM_PCIE_ATS_CNTL_VF_0` through `VF_31`: PCIe ATS enable fields; PF/global form also includes `STU`.
- `MMMC_VM_MARC_*`: MARC base, relocation, length, enable, and read-only fields for four MARC regions.
- `MMMC_VM_NB_*`, `MMMC_VM_FB_*`, `MMMC_VM_SYSTEM_APERTURE_*`, `MMMC_VM_AGP_*`: framebuffer, MMIO, DRAM, system aperture, and AGP aperture address fields.
- `MMVM_CONTEXT*_PAGE_TABLE_*`: repeated page-table base, start, end, and reserve fields for contexts 0-15.
- `MMVM_INVALIDATE_ENG0_*` through visible start of `ENG6_*`: invalidation engine semaphore, request, ack, address range, and reserve fields. Request fields cover per-VMID invalidation, flush type, L2 PTE/PDE invalidation, L1 PTE invalidation, fault-status clearing, request logging, and 4K-page-only invalidation.

Dependencies and integration role:

- This header is intended to be consumed by AMDGPU driver C code that reads or writes memory-mapped hardware registers using symbolic masks and shifts rather than literal bit positions.
- It likely pairs with a corresponding register-offset header for the same ASIC/IP block; this file only defines field layout, not register addresses.
- The constants are ABI/hardware-interface relevant: changing a mask or shift changes how the driver programs GPU MMU, virtualization, ATS/IOMMU, cache, invalidation, and performance-counter hardware.

Risks:

- The chunk starts mid-definition (`OTECTION_FAULT_STATUS_ADDR_MASK`) and ends mid-symbol (`MMVM_INVA`), so the full file context, include guards, and some adjacent definitions are not visible.
- Many groups are mechanically repeated across contexts, virtual functions, performance counters, and invalidate engines. Copy/paste or generator errors would be hard to spot by inspection but could misprogram only one context/VF/engine.
- Address fields are split across low/high registers with masks such as `0xFFFFFFFFL`, `0x0000000FL`, `0x000FFFFFL`, or `0xFFFFF000L`; callers must apply the matching shift/mask pair and preserve alignment semantics.
- Several masks touch high bits, e.g. `0x80000000L`. Code using signed intermediates or incorrect integer widths could produce subtle bugs; these constants should be used with appropriate unsigned register types.
- Fault control bits include crash, retry, interrupt, and default-permission behavior. Incorrect composition can affect system stability or mask important GPU VM faults.
- Invalidation request/ack programming is synchronization-sensitive: semaphore and per-VMID ack bits imply ordering/polling requirements in consuming code, though those rules are not visible in this header.

Study notes:

- Treat names as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; use the shift to place/extract raw field values and the mask to clear/isolate them.
- Repeated context definitions share identical control layout for contexts 0-15 in the visible chunk.
- Repeated VF definitions show a 32-VF virtualization model for framebuffer sizing and ATS enable control.
- `*_LO32`/`*_HI32` pairs generally represent split 64-bit or wider page/address values; high logical page-number fields are often only 4 or 5 bits here.
- The visible addressBlock comments divide the generated register namespace by decoder/block: `mmvml2vcdec`, `mmvml2pldec`, `mmvml2prdec`, shared HV/PF/VC decoders, ATC L2 perf decoders, page-table decoder, and invalidation decoder.
- Because this is generated-style hardware definition code, edits should normally come from the authoritative register database/generator rather than hand patches unless fixing a known erratum.
