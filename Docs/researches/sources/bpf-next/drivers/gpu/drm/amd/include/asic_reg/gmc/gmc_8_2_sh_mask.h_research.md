# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_2_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_2_sh_mask.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_2_sh_mask.h/chunk-faba235359f3-00001-of-00002_research.md` |
| 2 | 262144-420746 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_2_sh_mask.h/chunk-faba235359f3-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-faba235359f3-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_2_sh_mask.h`

This is a generated-style AMD GPU register bitfield header for the GMC 8.2 memory controller block. It contains only preprocessor constants: each hardware register field is represented as a `*_MASK` and matching `*__SHIFT` macro for extracting, setting, or testing bitfields in 32-bit MMIO register values.

Important symbol families visible in this chunk include:

- `MC_CONFIG`, `MC_CONFIG_MCD`, `MC_CG_CONFIG*`: memory-channel write/read enable controls, index-mode enables, and clock-gating configuration.
- `MC_ARB_*`: memory-controller arbitration, aging, retry/replay, ECC/GECC, refresh, timing, power, busy-status, latency, and grouping controls.
- `MC_CITF_*`: client interface credits, return modes, DAGB delay, write/read throttling, performance monitor, and clock-gating fields.
- `MC_HUB_*`: hub read/write datapath controls, status, credits, idle/atomic idle status, client-specific request/write datapath controls, and blackout/stall behavior.
- `MC_RPB_*`: request/return path buffer configuration, arbitration, write-combine, queue mapping, performance counters, and TCI controls.
- `MC_SHARED_*`: channel mapping/remapping, virtualization flags, blackout control, active VF/PF identifiers.
- `MC_VM_*`: framebuffer, AGP, system aperture, DC write regions, L1 TLB controls/debug/status, and VM steering fields.
- `MC_XPB_*`: crossbar/peer/P2P routing, aperture maps, peer system BARs, write-combine buffer status, interface config/status, clock gating, and routing reset/stall controls.
- `MC_XBAR_*`: crossbar address decode, remote routing, credits, channel remapping, arbitration, and burst configuration.

There are no functions, structs, includes, or runtime dependencies in the visible chunk beyond the C preprocessor. Its integration role is to provide symbolic bit definitions consumed by AMD DRM/GMC driver code when programming or decoding ASIC registers. The companion address/register-name header is not shown here, so this file only describes field layout, not register offsets.

Main risks are hardware-coupled correctness and macro consistency. A wrong mask or shift can silently program the wrong hardware bit, misdecode status, or corrupt memory-controller setup. Many repeated field layouts differ subtly by client or channel, so copy/paste edits are risky. Several reserved/debug/TBD fields are exposed as macros, which can tempt callers to write undocumented bits. The file is also chunked and ends mid-definition at `MC_XBAR_ARB_MAX_B...`, so this view is incomplete.

Study notes: treat macro names as `REGISTER__FIELD_MASK` plus `REGISTER__FIELD__SHIFT`. Use the mask before shifting when extracting, and preserve unrelated bits on writes. Pay attention to repeated per-channel/per-client families such as `MCDW/MCDX/...`, `SDMA0/SDMA1`, `VCE0/VCE1`, `RDREQ/WDP/WRRET`, and `GFX/SYS/OTH`; similar names do not always imply identical field positions or semantics.

### Chunk 2: `chunk-faba235359f3-00002-of-00002`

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
