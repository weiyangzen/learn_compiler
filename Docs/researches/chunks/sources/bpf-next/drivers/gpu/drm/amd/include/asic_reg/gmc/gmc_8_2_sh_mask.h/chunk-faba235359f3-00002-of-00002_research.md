## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_2_sh_mask.h`

This chunk is the latter part of an AMD GPU register bitfield mask header for GMC 8.2. It contains only preprocessor `#define`s for register field masks and shift positions, ending the include guard with `#endif /* GMC_8_2_SH_MASK_H */`. The first visible token is truncated (`URST__WR_PORT2_MASK`), so the chunk begins mid-file.

Important symbols are organized by hardware block/register prefix:

- `MC_XBAR_*`: crossbar arbitration and FIFO monitor fields, including burst sizes, monitor thresholds, trigger IDs, and result counters.
- `MC_*_PERFCOUNTER*`, `ATC_PERFCOUNTER*`, `CHUB_ATC_PERFCOUNTER*`, `MC_GRUB_PERFCOUNTER*`: performance counter low/high result registers, per-counter config fields, result control, enable/clear bits, trigger selectors, compare values, and saturation behavior.
- `ATC_*`: address translation cache / ATS control, debug, fault status, L1/L2 cache/TLB controls, parity/error injection, VMID/PASID mapping, VMID outstanding status, and SMU power status fields.
- `GMCON_*`: GMC control register engine RAM access, execution controls, stutter/deep-sleep controls, save ranges/exclusion sets, performance monitor fields, PGFSM access, masks, debug state, and power/stutter policy controls.
- `VM_*`: GPU VM L2 cache controls, invalidation request/response domains, context enable/fault controls, protection fault status/address fields, page-table base/start/end fields, PRT aperture/control fields, context disable mask, bank selection, identity aperture, and virtual-function framebuffer size/offset registers.
- `MC_VM_*`: MMIO aperture, PCI control, top-of-DRAM registers, MARC base/relocation/length/control fields.
- `MC_ARB_*`, `MC_FUS_*`, `MC_GRUB_*`: memory arbitration priority, harsh/grub scheduling controls, DRAM chip-select/base/address mapping, garlic arbitration/isoc priority/credits, probe mapping/credits, feature toggles, and TCB indexed data access.
- `MCIF_WB_*`: writeback buffer manager control/status, buffer pitch, per-buffer status/address/offset fields, arbitration, urgency watermark, debug index/data, VCE control, and VMID filtering.

The naming convention is consistent: `REGISTER__FIELD_MASK` gives the raw bit mask and `REGISTER__FIELD__SHIFT` gives the right-shift amount. Consumers are expected to compose register values with mask/shift operations or helper macros from surrounding AMDGPU register code. No functions, structs, enums, includes, or executable logic are visible in this chunk.

Dependencies are implicit: these macros only become meaningful when paired with address/register-name headers for GMC 8.2 and with driver code that performs MMIO reads/writes. This file does not declare register addresses itself in the visible chunk; it supplies bitfield layout metadata for code that already knows which register to access.

Integration role: this is ABI/binary-tooling-relevant hardware definition data. Incorrect masks or shifts would directly change programmed MMIO values, affecting memory controller arbitration, VM fault handling, ATS/PASID behavior, cache invalidation, power/stutter controls, writeback buffer operation, and diagnostic/performance counter interpretation.

Risks:

- Many fields control fault handling, invalidation, PASID/VMID mapping, cache behavior, parity injection, and power state transitions; misuse can cause GPU hangs, bad memory translations, missed faults, or corrupted diagnostics.
- Repeated register families use near-identical layouts with small variations; copy/paste mistakes are hard to spot by inspection.
- Some symbols include doubled `_MASK_MASK` naming, e.g. `VM_FAULT_CLIENT_ID__MEMORY_CLIENT_MASK_MASK` and `MCIF_WB_HVVMID_CONTROL__MCIF_WB_ALLOWED_VMID_MASK_MASK`; this appears intentional for fields whose names include `MASK`, but tooling that parses names naïvely may mishandle them.
- Several indexed families span VMIDs/domains/buffers 0-15 or 1-4; callers must not assume contiguous address layout from these mask names alone.

Study notes: read this header as generated hardware register metadata, not handwritten driver logic. For each register write in the driver, locate the corresponding `*_MASK` and `*__SHIFT` pair here, then verify the target register address in the companion offset/header file. Pay special attention to invalidation, VM context, ATS, and fault-status fields because they define the memory-management contract between software and the GPU.
