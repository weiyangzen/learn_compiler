# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_2_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_2_0_sh_mask.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_2_0_sh_mask.h/chunk-3bbcbb2e9471-00001-of-00002_research.md` |
| 2 | 262144-319681 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_2_0_sh_mask.h/chunk-3bbcbb2e9471-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-3bbcbb2e9471-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_2_0_sh_mask.h`

**Purpose:** Partial generated AMDGPU ASIC register field definition header for MMHUB 4.2.0. It defines C preprocessor constants for bit shifts and masks used to read, compose, and decode 32-bit MMHUB hardware registers.

**Important symbols/configuration:** The file is guarded by `_mmhub_4_2_0_SH_MASK_HEADER` and contains only `#define` constants. Naming follows `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Visible address blocks cover DAGB control, CANE clock-gating override, MMUTCL2/MMVM shared and L2 page-fault blocks, MM/ATC/L2 performance counters, frame-buffer/AGP/system apertures, VM context controls, context disable bits, invalidate engine semaphores/requests/acks, and invalidate address ranges.

Key register groups visible include `MMVM_L2_CNTL*`, `MMVM_L2_STATUS`, `MMVM_L2_PROTECTION_FAULT_*`, `MMVM_CONTEXT0_CNTL` through `MMVM_CONTEXT15_CNTL`, `MMVM_INVALIDATE_ENG0_*` through `MMVM_INVALIDATE_ENG17_*`, `MMMC_VM_*`, `MMUTCL2_*`, and `MM_ATC_L2_*`. Several repeated register families expose identical bit layouts across numbered contexts, counters, or invalidate engines.

**Dependencies:** This chunk has no includes and no executable code. It depends on consumers knowing the corresponding register offsets from another generated header and using these mask/shift symbols consistently, likely through register field helper macros elsewhere. The constants are ABI/hardware-interface data: names and bit positions must match the MMHUB 4.2.0 hardware specification.

**Integration role:** Consumers use these macros when programming MMHUB virtual memory behavior: L2 cache enable/invalidation, page table depth/block size, protection fault handling, dummy/default fault pages, address apertures, VMID invalidation, semaphore/ack handling, clock-gating controls, and performance counter setup/readout. The header is meant to be paired with MMHUB register address definitions for low-level AMDGPU driver register access.

**Risks:** Correctness is entirely data-driven; a wrong mask or shift can silently program the wrong hardware field. Some visible definitions are asymmetric: `DAGB*_CNTL_MISC2__DISABLE_MCA_INTR_REQ_FGCG__SHIFT` appears without a matching visible mask, and `MMVM_L2_STATUS__FOUND_PDE3_CACHE_PARITY_ERRORS__SHIFT` appears without a visible mask before the next register. That may be intentional generated output, but it is worth checking against the full generated file/spec. The chunk ends mid-definition at `MMVM_CONTEXT13_PAGE_TABLE_BASE_ADDR_LO32__...`, so the file cannot be assessed for completion from this view alone.

**Study notes:** Treat this file as generated hardware metadata, not hand-written logic. The useful way to study it is by grouping register families: global MMHUB/L2 controls, page-fault reporting, VM context setup, invalidation engines, aperture/base-address registers, and performance counters. Pay attention to field widths implied by masks, especially VMID/context bitmaps, physical/logical address high/low splits, and interrupt/fault enable defaults.

### Chunk 2: `chunk-3bbcbb2e9471-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_2_0_sh_mask.h`

This chunk is a generated-style AMDGPU MMHUB 4.2.0 register bitfield mask header. It defines `#define` constants for register field shifts and masks, used by C driver code to compose, extract, and validate MMHUB/MMVM/ATC register values without hard-coded bit arithmetic at call sites.

Important symbols are organized by register comments and address blocks. The first visible group covers `MMVM_CONTEXT13/14/15_PAGE_TABLE_BASE_ADDR_*`, then `MMVM_CONTEXT0..15_PAGE_TABLE_START_ADDR_*` and `END_ADDR_*`. These expose low 32-bit logical page number fields with full `0xFFFFFFFFL` masks and high 13-bit fields with `0x00001FFFL` masks. This strongly suggests users must split page-table base/start/end addresses across paired LO32/HI32 registers and avoid writing high bits outside the documented 13-bit range.

The `MMVM_L2*_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` families define repeated per-context cache fragment fields: `L2_CACHE_SMALLK_FRAGMENT_SIZE`, `L2_CACHE_BIGK_FRAGMENT_SIZE`, and `BANK_SELECT`. These are duplicated for context 0 through 15 plus a non-context-specific register, all with the same shifts and masks. The repetition is ABI-relevant for low-level tooling because register programming must preserve per-context naming and exact bit layout.

The `mmhub_mmutcl2_mmvmsharedvfdec` and `mmhub_mmutcl2_mmvmsharedhvdec` blocks expose virtualization, PCIe, MMIO, DRAM aperture, XGMI, and GPUIOV controls. Notable registers include `MMVM_PCIE_ATS_CNTL` for ATS enable/STU fields, `MMMC_SHARED_VIRT_RESET_REQ` for VF/PF reset request bits, `MMMC_VM_XGMI_GPUIOV_ENABLE` for VF0-VF7/PF enables, and address range masks for cacheable DRAM, local sysmem, and LPDDR apertures.

The `mmhub_mmutcl2_mmatcl2dec` block defines ATC L2 translation/cache controls. Key registers include `MM_ATC_L2_CNTL`, `MM_ATC_L2_CNTL2` through `CNTL5`, `MM_ATC_L2_CACHE_DATA0..2`, `MM_ATC_L2_STATUS`, and clock/power-related controls such as `MM_ATC_L2_MISC_CG` and `MM_ATC_L2_CGTT_CLK_CTRL`. These constants are likely consumed by MMHUB init, tuning, debug, or suspend/resume paths that need exact register field encodings.

Dependencies are purely preprocessor-level: this chunk declares constants and contains no functions, structs, includes, or runtime logic. It depends on surrounding header context for include guards, register address definitions, and consumers that pair these `_SHIFT`/`_MASK` names with register offsets.

Integration role: this file is a hardware contract layer between AMDGPU driver code and MMHUB 4.2.0 silicon registers. Any compiler, static analysis, binding generator, or binary-tooling study should treat these macros as source-of-truth bitfield metadata, not behavior.

Risks: the file is highly repetitive and generated-looking, so copy/paste or generator errors would be hard to catch visually. All constants use `L`-suffixed masks; consumers should ensure correct integer width/sign behavior when combining with 32-bit register values. Partial writes must preserve unrelated bits outside masks, especially in control registers with sparse high-bit fields like `ATC_ENABLE`, `ENABLE_PF`, and clock-gating disable/override bits.

Study notes: focus on naming convention: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. For address registers, study LO32/HI32 pairing and high-field width limits. For contexted registers, compare context 0-15 definitions mechanically because semantic differences are not visible in this chunk.
