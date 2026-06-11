# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_3_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_3_0_sh_mask.h`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_3_0_sh_mask.h/chunk-b38d0a921e00-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_3_0_sh_mask.h/chunk-b38d0a921e00-00002-of-00003_research.md` |
| 3 | 524288-729810 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_3_0_sh_mask.h/chunk-b38d0a921e00-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-b38d0a921e00-00001-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_3_0_sh_mask.h`

Purpose: This is an AMDGPU hardware register bitfield header for MMHUB 3.3.0, specifically the `mmhub_dagbdec` address block visible in this chunk. It defines C preprocessor constants for register field shifts and masks, enabling driver code to pack, extract, or modify MMHUB DAGB read/write arbitration, bandwidth, credit, clock-gating, pending-status, override, FIFO, and performance-counter fields.

Important symbols/configuration:
- Header guard: `_mmhub_3_3_0_SH_MASK_HEADER`.
- The file is entirely macro definitions; there are no functions, structs, enums, or includes in the visible chunk.
- `DAGB0_RDCLI0` through `DAGB0_RDCLI30` and `DAGB0_WRCLI0` through `DAGB0_WRCLI30` share a repeated client-control layout:
  - `VIRT_CHAN`, `CHECK_TLB_CREDIT`, `URG_HIGH`, `URG_LOW`
  - max/min bandwidth enable and value fields
  - `OSD_LIMITER_ENABLE`, `MAX_OSD`
- Read/write global controls include:
  - `DAGB0_RD_CNTL`, `DAGB0_WR_CNTL`
  - IO/GMI priority override controls
  - address/data DAGB controls
  - clock-gating controls such as `*_CGTT_CLK_CTRL` and `DAGB0_L1TLB_*_CGTT_CLK_CTRL`
- Credit-related registers include:
  - `DAGB0_RD_TLB_CREDIT`, `DAGB0_WR_TLB_CREDIT`
  - `DAGB0_WR_DATA_CREDIT`, `DAGB0_WR_MISC_CREDIT`
  - `DAGB0_WR_DATA_FIFO_CREDIT_CNTL1`, `DAGB0_WR_ATOMIC_FIFO_CREDIT_CNTL1`
- Status/diagnostic registers include:
  - `*_PENDING` busy masks, usually full-width `0xFFFFFFFFL`
  - FIFO and credit fullness masks
  - performance counter low/high/config fields, with the chunk ending mid-definition at `DAGB0_PERFCOUNTER0_CF`.

Dependencies: This header depends on consumers knowing the corresponding register addresses from another generated AMD register header. These macros only describe field positions and masks, not MMIO offsets or access methods. It is intended to be consumed by AMDGPU register helper macros or direct bit manipulation in driver code.

Integration role: This file is ABI/binary-tooling relevant because it encodes hardware register layout constants. Driver initialization, power management, memory hub arbitration, performance monitoring, and debug paths can use these masks to write exact 32-bit MMIO values expected by MMHUB 3.3.0 hardware.

Risks:
- Any incorrect shift or mask silently programs the wrong hardware bits.
- The heavy repetition across read/write client blocks increases copy-generation risk, though the visible layouts are mostly consistent.
- `L`-suffixed masks assume a suitable integer width in consumers; callers should avoid sign-extension issues when combining with wider types.
- This chunk is incomplete, ending inside the `DAGB0_PERFCOUNTER0_CFG` area, so later perf-counter definitions and the final header close are not visible.

Study notes:
- Treat this as generated hardware metadata, not hand-authored logic.
- Read and write paths mirror each other closely, but not perfectly: for example `DAGB0_WR_CNTL` has `UPDATE_FED` and `UPDATE_NACK`, while `DAGB0_RD_CNTL` has `SHARE_VC_NUM`.
- Client burst/lazy timer registers pack eight 4-bit client fields per 32-bit register.
- Pending/override registers commonly expose one bit per client across the full 32-bit mask.
- The naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, which is the key pattern for locating and applying fields.

### Chunk 2: `chunk-b38d0a921e00-00002-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_3_0_sh_mask.h`

This chunk is a generated-style AMD GPU MMHUB 3.3.0 register bitfield header. It defines `__SHIFT` and `__MASK` macros for hardware registers, with no functions, structs, includes, or executable logic visible. The chunk begins mid-definition and ends mid-`MMVM_CONTEXT7_CNTL`, so it is only a partial view of the file.

Important register groups visible:

- `DAGB0_*`: performance counters, L1 TLB register read/write controls, SDP bandwidth, priority, VC mapping, credits, error status, request controls, arbitration, clock gating, and latency sampling.
- `PCTL_*`: MMHUB power/control state, deep sleep overrides, slice-level deep sleep allow masks, RENG RAM/index/data controls, register-save ranges/exclusions, status, and PCTL performance counters.
- `MMMC_VM_MX_L1_*`: L1 TLB status and performance counter controls/results, plus TLS0 protection fault status/address fields.
- `MMVM_L2_SAW_*`: L2 cache/control, invalidation, context 0 page table configuration, context disable masks, and busy pipe status.
- `MM_ATC_L2_*`: address translation cache L2 controls, cache data registers, fragment sizing, status/parity, clock gating, memory power, and SDP port clock enable fields.
- `MMVM_L2_*`: main VM L2 cache controls, protection fault controls/status/addresses, identity aperture/offset fields, bank selection, parity injection/checking, clock gating, credit safety, cache dump controls, and context control registers.
- `MMVM_CONTEXT0_CNTL` through visible `MMVM_CONTEXT7_CNTL`: repeated per-context VM enable, page table depth/block size, retry behavior, and protection fault interrupt/default controls.

Dependencies are entirely macro-level in this chunk. The definitions are meant to be consumed by driver code that reads/modifies MMIO registers using these masks and shifts. The file’s integration role is ABI-like: these constants encode the hardware contract between the AMD DRM driver and MMHUB silicon/register spec.

Risks and cautions:

- Values must match the hardware spec exactly; a single wrong shift or mask can corrupt unrelated register fields.
- Several fields are write/control sensitive: invalidation bits, clear-fault bits, crash-on-fault bits, power-gating/deep-sleep bits, and clock-gating overrides.
- Repeated context and slice macros invite copy/paste drift; context/slice index differences should be checked carefully.
- High-bit masks such as `0x80000000L` are common; call sites should use compatible unsigned-width handling when combining or shifting values.
- Reserved fields and full-width masks should not be treated as permission to write arbitrary values.

Study notes: read this as a register map, not behavior. Pair each `REGISTER__FIELD__SHIFT` with its matching `REGISTER__FIELD_MASK`; call sites typically compute field values by shifting and masking. The main conceptual areas are MMHUB request arbitration/SDP flow control, power management via PCTL, VM L1/L2 translation cache control, protection fault capture, and per-VM-context page table configuration.

### Chunk 3: `chunk-b38d0a921e00-00003-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_3_0_sh_mask.h`

Partial view of an AMD GPU MMHUB 3.3.0 register shift/mask header. This chunk contains only preprocessor constants, no executable code. It defines bit positions (`__SHIFT`) and bit masks (`_MASK`) for programming MMHUB/MMU/TLB-related hardware registers.

Purpose: provide register field metadata for AMDGPU driver code that builds or decodes 32-bit register values. The visible area covers VM context control, VMID invalidation engines, page table base/start/end fields, L2/TLB/cache/performance counter controls, aperture/system memory settings, PCI/ATS/IOMMU controls, and GPU virtual address translation assist registers.

Important symbols and configuration:
- `MMVM_CONTEXT8_CNTL` through `MMVM_CONTEXT15_CNTL`: repeated per-context controls for enabling VM contexts, page table depth/block size, retry behavior, and protection fault interrupt/default handling for range, dummy page, PDE0, valid, read, write, and execute faults.
- `MMVM_CONTEXTS_DISABLE`: bit-per-context disable mask for contexts 0-15.
- `MMVM_INVALIDATE_ENG{0..17}_SEM`: one-bit semaphore fields for each invalidate engine.
- `MMVM_INVALIDATE_ENG{0..17}_REQ`: invalidation request fields including per-VMID invalidate bits, flush type, L2 PTE/PDE invalidation, L1 PTE invalidation, protection fault status address clearing, and 4K-only invalidation.
- `MMVM_INVALIDATE_ENG{0..17}_ACK`: per-VMID acknowledge and semaphore status fields.
- `MMVM_INVALIDATE_ENG{0..17}_ADDR_RANGE_{LO32,HI32}`: logical page address range fields for scoped invalidations.
- `MMVM_CONTEXT{0..15}_PAGE_TABLE_BASE_ADDR_{LO32,HI32}`: page directory entry base address halves.
- `MMVM_CONTEXT{0..15}_PAGE_TABLE_START_ADDR_{LO32,HI32}` and `END_ADDR_{LO32,HI32}`: logical page number range bounds.
- `MMVM_L2*_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES`: L2 cache fragment size and bank selection fields, global and per-context.
- Performance counter groups for `MMMC_VM_L2`, `MMUTCL2`, `MM_ATC_L2`, and `MML2TLB`: config fields for event select ranges, mode, enable, clear, result control, counter low/high, compare values.
- Shared/aperture controls: `MMVM_PCIE_ATS_CNTL`, `MMMC_VM_NB_*`, `MMMC_VM_FB_*`, `MMMC_VM_SYSTEM_APERTURE_*`, `MMMC_VM_APT_CNTL`, local FB/sysmem address ranges, and clock/power controls.
- Virtualization/IOMMU/translation assist fields: `MMMC_SHARED_*`, `MMUTCL2_TRANSLATION_BYPASS_BY_VMID`, `MMVM_IOMMU_*`, `MMUTC_TRANSLATION_FAULT_CNTL*`, `MMUTC_GPUVA_VMID_TRANSLATION_ASSIST_*`, and `MM_ATC_L2_IOV_MODE_CNTL`.

Dependencies: this header depends only on the C preprocessor. It is meant to be included by AMDGPU MMHUB/MMU implementation code alongside corresponding register offset headers. The constants are ABI-like hardware definitions: callers combine masks and shifts with register access helpers, but no helper macros are visible in this chunk.

Integration role: driver code uses these definitions to program hardware registers without hard-coded magic numbers. The repeated context and invalidate-engine families suggest loops or indexed register tables elsewhere map context/engine numbers to register addresses, while this file supplies field encodings.

Risks:
- Values are hardware-contract constants; any incorrect mask or shift can silently misprogram VM translation, invalidation, protection fault routing, or performance counters.
- Many repeated blocks differ only by index, so copy/paste drift is a real maintenance risk.
- Partial chunk begins mid-definition (`1000L`), so context before `MMVM_CONTEXT7_CNTL` is unavailable.
- Masks use `L` suffix; consumers should ensure register operations use appropriate unsigned-width types to avoid sign/width surprises on unusual build targets.

Study notes:
- Most fields are conventional 32-bit packed register fields: `(value << SHIFT) & MASK`.
- VM contexts are 0-15; invalidate engines are 0-17 in this chunk.
- Address fields are split into low/high 32-bit registers, but some high fields expose only 4 or 5 meaningful bits.
- Fault-control fields distinguish interrupt enable from default behavior for each protection-fault category.
- Performance counter blocks share the same layout across multiple MMHUB sub-blocks, useful when comparing instrumentation support.
