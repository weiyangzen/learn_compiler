# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_sh_mask.h`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_sh_mask.h/chunk-eb45e923eafe-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_sh_mask.h/chunk-eb45e923eafe-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_sh_mask.h/chunk-eb45e923eafe-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_sh_mask.h/chunk-eb45e923eafe-00004-of-00005_research.md` |
| 5 | 1048576-1120270 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_sh_mask.h/chunk-eb45e923eafe-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-eb45e923eafe-00001-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_sh_mask.h`

**Purpose:**  
Partial AMDGPU MMHUB 9.3.0 register field mask/shift header. It defines C preprocessor constants for bit positions and masks used to program or decode MMHUB DAGB decoder registers, mainly `DAGB0_*` and the beginning of `DAGB1_*`.

**Important Symbols / Configuration:**  
- Header guard: `_mmhub_9_3_0_SH_MASK_HEADER`.
- Register field convention:
  - `REGISTER__FIELD__SHIFT` gives the bit offset.
  - `REGISTER__FIELD_MASK` gives the masked bit range.
- Visible register groups include:
  - `DAGB0_RDCLI0` through `DAGB0_RDCLI15`: read client virtual channel, TLB credit checking, urgency thresholds, bandwidth limits, OSD limits.
  - `DAGB0_WRCLI0` through `DAGB0_WRCLI15`: matching write client controls.
  - `DAGB0_RD_CNTL`, `DAGB0_WR_CNTL`: shared read/write control fields such as `SCLK_FREQ`, bandwidth windows, IO level override, and shared VC count.
  - `DAGB0_*_GMI_CNTL`: EA credit, level, max burst, lazy timer.
  - `DAGB0_*_ADDR_DAGB`, `DAGB0_WR_DATA_DAGB`: DAGB enable, jump-ahead, self-init disable, `WHOAMI`.
  - `DAGB0_*_VC[0-7]_CNTL`: per-virtual-channel storage/EA credit, bandwidth, and OSD limit fields.
  - Pending/status registers such as `DAGB0_RDCLI_*_PENDING` and `DAGB0_WRCLI_*_PENDING` expose full-width `BUSY` masks.
  - Clock-gating controls: `*_CGTT_CLK_CTRL` for RD/WR, L1TLB, and ATCVM paths.
  - Performance counter definitions: `DAGB0_PERFCOUNTER_*`.
  - Reserved full-width registers: `DAGB0_RESERVE0` through `DAGB0_RESERVE17`.
  - Start of `DAGB1_RDCLI*` and `DAGB1_RD_*` definitions appears near the end of the chunk.

**Dependencies:**  
This header has no includes and no functions. It depends only on the C preprocessor and the surrounding AMDGPU register-access code using these macros with MMIO read/write helpers or bitfield helpers.

**Integration Role:**  
This file is hardware ABI/register-description source for AMDGPU. It lets driver code manipulate MMHUB 9.3.0 registers without hardcoding bit positions inline. It is likely paired with address-definition headers for the same block; this chunk provides masks/shifts, not register addresses.

**Risks:**  
- Values are hardware-contract constants; incorrect edits can cause GPU memory hub misconfiguration, hangs, performance regressions, or invalid diagnostics.
- Heavy repetition means copy/paste mistakes are easy, especially across `RD`/`WR`, `DAGB0`/`DAGB1`, and client index ranges.
- Many masks use `L` suffix and full-width values like `0xFFFFFFFFL`; consumers should treat them as 32-bit register masks despite host C integer width differences.
- The provided chunk ends mid-definition at `DAGB1_RD_CNTL_MISC__EA_POOL_CREDIT_`, so this is not a complete view of the file.

**Study Notes:**  
The visible layout is highly regular. Study one client-control block, then generalize: client registers map fields like virtual channel, urgency, bandwidth, and OSD into fixed bit ranges; VC control registers map credits and bandwidth controls; packed client burst/timer registers store eight 4-bit client or VC values per 32-bit register. This header is best read alongside the matching register-address header and the AMDGPU code that writes MMHUB/DAGB configuration.

### Chunk 2: `chunk-eb45e923eafe-00002-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_sh_mask.h`

This chunk is a generated-style AMD GPU MMHUB 9.3.0 register bitfield header. It defines `#define` constants for register field shifts and masks, not executable logic. The visible portion covers `DAGB1` read/write arbitration and credit controls, then transitions into the `mmhub_ea_mmeadec` address block with `MMEA0_*` DRAM/IO grouping, priority, address normalization, and address decode fields.

Important symbol patterns:

- Every register field appears as paired macros:
  - `REG__FIELD__SHIFT`
  - `REG__FIELD_MASK`
- `DAGB1_WRCLI0` through `DAGB1_WRCLI15` share identical layouts for virtual channel, TLB credit checking, urgency thresholds, max/min bandwidth, and OSD limiting.
- `DAGB1_WR_VC0_CNTL` through `DAGB1_WR_VC7_CNTL` define per-virtual-channel storage/EA credits, bandwidth, and OSD limits.
- Pending-state registers such as `DAGB1_RDCLI_*_PENDING` and `DAGB1_WRCLI_*_PENDING` expose a full-width `BUSY` bitmask.
- Clock-gating controls appear for `DAGB1_WR_CGTT_CLK_CTRL`, `DAGB1_L1TLB_WR_CGTT_CLK_CTRL`, and `DAGB1_ATCVM_WR_CGTT_CLK_CTRL`, with delay, hysteresis, soft-stall override, and light-sleep override bits.
- Performance counter macros define low/high counter fields and config controls: `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, `CLEAR`, plus result control triggers.
- `MMEA0_DRAM_*` and `MMEA0_IO_*` sections map client IDs to groups, groups to virtual channels, lazy/flush timers, burst limits, priority aging/queueing/fixed/urgency coefficients, and urgency masks.
- `MMEA0_ADDRNORM_*` and `MMEA0_ADDRDEC*_*` define address range validation, interleave settings, base/limit/offset addresses, DRAM hole handling, hashing, chip-select enable/base/mask/config, and column/row/bank/rank selection fields.

Dependencies are purely preprocessor-level. This file likely depends on companion register address headers for the actual register offsets; this chunk only supplies field encodings. Consumers are expected to combine these macros with register read/modify/write helpers elsewhere. The `L` suffix on masks makes constants long integer literals, matching the style used by AMD register headers.

Integration role: this header is ABI/binary-tooling-relevant because these constants encode hardware register layouts. Driver code, diagnostics, firmware-adjacent tooling, or register dump decoders can use these masks and shifts to pack/unpack MMHUB control words. The visible names indicate this chunk participates in GPU memory hub request routing, arbitration, credit management, address decode, and performance observation.

Risks:

- This is a partial chunk beginning mid-definition, so the first visible `MASK 0x00001FC0L` has no complete macro name in view.
- The repeated blocks are easy to mechanically edit incorrectly; one wrong shift/mask can silently program the wrong hardware bit.
- Many fields occupy high bits, including `0x80000000L`; signedness assumptions in consumers could matter if stored in signed 32-bit types.
- Full-width masks like `0xFFFFFFFFL` should be treated as 32-bit register values despite the host C type width.
- No semantic enums are present for field values, so callers must know valid encodings from external hardware documentation or other source files.

Study notes: read this as a register schema, not hand-written logic. Focus on repeated layouts: `CLI`, `VC`, `CID`, `GROUP`, `CS`, `BANK`, `ROW`, and `COL` patterns reveal the hardware organization. When tracing usage, search for exact macro prefixes such as `DAGB1_WR_CNTL_MISC__`, `MMEA0_ADDRNORM_BASE_ADDR0__`, or `MMEA0_IO_RD_PRI_URGENCY_MASK__` in source files that perform MMIO register programming.

### Chunk 3: `chunk-eb45e923eafe-00003-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_sh_mask.h`

This chunk is a generated-style AMD GPU MMHUB 9.3.0 register field header. It defines C preprocessor constants for bit shifts and masks used to pack, unpack, or update 32-bit MMHUB register fields. The visible range covers the tail of `MMEA0` priority/arbiter/error/perf definitions and a large part of the equivalent `MMEA1` register field set.

Important symbol patterns:

- Every register field uses paired macros:
  - `REGISTER__FIELD__SHIFT`
  - `REGISTER__FIELD_MASK`
- Constants are raw integral literals, usually 32-bit masks with `L` suffix.
- Repeated `CID0`-`CID31` macros map client IDs into groups or urgency masks.
- `GROUP0`-`GROUP3` fields configure arbitration priority, aging, queuing, fixed priority, urgency, lazy request accumulation, CAM depth, reorder limits, and quantum thresholds.
- `VC0`-`VC7` fields configure virtual-channel mapping, reserved tags, reserved credits, and read-only VC behavior.
- Address normalization and decode fields include `ADDRNORM_*`, `ADDRDEC_*`, `BASE_ADDR`, `LIMIT_ADDR`, `ADDR_MASK`, column/row/bank selectors, chip-select enable fields, hash controls, DRAM hole controls, and interleave controls.
- Diagnostics/performance/error macros include `PERFCOUNTER_*`, `LATENCY_SAMPLING`, `EDC_CNT`, `EDC_MODE`, `ERR_STATUS`, and DSM error-injection controls.

Dependencies are purely preprocessor-level. This chunk includes no types, functions, includes, or conditional compilation. Consumers are expected to combine these masks and shifts with register read/write helpers elsewhere in the AMD DRM driver. The file is ABI/binary-tooling relevant because these constants encode hardware register layout; changing any value changes how the driver programs MMHUB hardware.

Integration role: this header is a register-description layer for lower-level GPU initialization, memory-controller/MMHUB setup, arbitration tuning, address decoding, performance counter setup, error reporting, and diagnostic injection paths. The visible `MMEA0` and `MMEA1` blocks are highly parallel, suggesting multiple MMHUB memory engine/arbitration instances with near-identical register layouts.

Risks:

- The chunk starts mid-definition (`MASK__CID5_MASK_MASK`) and ends mid-definition (`MMEA1_DSM_CNTL__WRET_TAGMEM_DSM_`), so this is not a complete parseable view.
- Because these are generated constants, manual edits are high risk; a single incorrect shift or mask can corrupt unrelated register fields.
- Many masks occupy high bits, e.g. `0x80000000L`; code using signed `long` assumptions or non-32-bit masking could behave unexpectedly across tooling.
- Repetition across `MMEA0`/`MMEA1`, read/write, DRAM/IO/GMI, and CS01/CS23 blocks makes copy-paste drift hard to spot.
- Empty comment markers such as `//MMEA0_DSM_CNTLB` and `//MMEA1_DSM_CNTL2B` appear without visible field macros in this chunk; consumers must not assume every named register has fields here.

Study notes:

- Read macro names right to left: register name, field name, then whether the macro is a shift or mask.
- For field extraction, use `(value & FIELD_MASK) >> FIELD__SHIFT`; for field insertion, shift first and mask to avoid bleeding into adjacent fields.
- The repeating layouts are useful anchors: `CLI2GRP_MAP0/1` packs 16 two-bit client group fields per register; priority coefficient registers pack four three-bit group fields; quantum threshold registers pack four eight-bit thresholds.
- Address decode sections are denser and more hardware-sensitive than arbitration sections; `BASE_ADDR`, `ADDR_MASK`, column/row/bank select, and hash macros should be treated as direct hardware layout definitions, not policy values.

### Chunk 4: `chunk-eb45e923eafe-00004-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_sh_mask.h`

This chunk is a later, partial slice of an AMD MMHUB 9.3.0 register-mask header. It defines `#define` constants for bit `__SHIFT` and `__MASK` values, grouped by hardware `addressBlock` comments. The file is data-only: no functions, structs, or logic, just the register-field metadata that low-level driver code uses to pack/unpack MMIO register values. In practice, this is part of the hardware interface contract: changing these constants would change how software programs the ASIC.

Important visible groups:
- `MMEA1_*`: error-detection / SRAM-test / clock-gating style controls such as `MMEA1_DSM_CNTL*`, `MMEA1_CGTT_CLK_CTRL`, `MMEA1_EDC_MODE`, `MMEA1_ERR_STATUS`, `MMEA1_MISC2`. These expose knobs for single-write enables, error injection, inject delay selection, clock-gating override, EDC/FUE behavior, and error-status reporting.
- `PCTL_*` and `PCTL{0,1,2}_*`: power/deep-sleep/power-gating control. `PCTL_MISC`, `PCTL_MMHUB_DEEPSLEEP`, `PCTL_PG_IGNORE_DEEPSLEEP`, `PCTL_PG_DAGB` cover deep-sleep state bits and policy. `PCTLx_RENG_*` and `PCTLx_STCTRL_REGISTER_SAVE_*` define register-engine execution controls and save/restore ranges/exclusions, which are relevant to suspend/resume or power-state transitions.
- `MC_VM_MX_L1_*`: L1 TLB status and perf counter programming. `*_STATUS` only exposes `BUSY` and parity flags; `*_PERFCOUNTER*_CFG`, `*_RSLT_CNTL`, `*_LO/HI` configure and read performance counters.
- `ATC_L2_*`: ATC L2 translation/cache control and status. `ATC_L2_CNTL*`, `ATC_L2_CACHE_DATA*`, `ATC_L2_STATUS*`, `ATC_L2_MISC_CG`, `ATC_L2_CGTT_CLK_CTRL` expose translation request counts, invalidation behavior, bank selection, parity/error status, cache-entry inspection, and power/clock tuning.
- `VM_L2_*`: VM L2 cache and protection-fault handling. `VM_L2_CNTL*`, `VM_L2_STATUS`, `VM_DUMMY_PAGE_*`, `VM_L2_PROTECTION_FAULT_*`, `VM_L2_CACHE_PARITY_CNTL` cover cache enablement/sizing, invalidation, dummy-page behavior, parity injection/checking, and detailed protection-fault policy and status.
- `VM_CONTEXT{0..15}_*`, `VM_CONTEXTS_DISABLE`, `VM_INVALIDATE_ENG{0..17}_{SEM,REQ,ACK,ADDR_RANGE_*}`: per-VMID context configuration and invalidate-engine control. Repeated per-context fields define page-table depth/block size and fault policy; repeated per-engine fields define semaphore gating, which VMIDs to invalidate, what cache levels to flush, and completion acknowledgement.

Dependencies and integration role:
- These macros are intended to be consumed by C code that reads/writes MMHUB registers and uses masks/shifts to assemble field values.
- The header implicitly depends on companion register-address definitions and MMIO access helpers elsewhere in the AMDGPU codebase, but those are not visible in this chunk.
- The repeated naming scheme suggests automated generation from a hardware register database; the driver likely treats this header as authoritative per-ASIC metadata.

Risks and maintenance concerns:
- The file has no type safety or validation; a wrong register/mask pairing will still compile and can silently program incorrect hardware bits.
- Repetition across `VM_CONTEXT0..15` and `VM_INVALIDATE_ENG0..17` makes copy/paste misuse easy when writing driver code.
- Some fields are subtle width encodings (`HI4`, `HI5`, `LO32`, per-bank selectors, per-VMID bitmaps). Misreading address granularity or high-bit width would cause hard-to-debug MMU faults.
- Control bits here include destructive/debug features such as error injection, parity mismatch forcing, crash-on-fault, and deep-sleep overrides; these are high-risk if enabled outside controlled paths.
- Because this is only a chunk, the file’s include guards, provenance comments, and earlier/later register groups are not visible.

Study notes:
- Read the header by `addressBlock`; that is the best clue to hardware subsystem boundaries.
- The naming convention is consistent: `REGISTER__FIELD__SHIFT` gives bit position, `REGISTER__FIELD_MASK` gives the full bitmask.
- Repeated blocks reveal programming patterns: configure VM contexts, trigger invalidations with `REQ`, wait on `ACK`/`SEM`, inspect `STATUS`, and manage fault-policy registers separately.
- For MMU-related learning, the densest visible area is the `VM_L2_*` plus `VM_CONTEXT*`/`VM_INVALIDATE_ENG*` region, since it shows cache control, fault handling, and TLB/cache invalidation wiring together.

### Chunk 5: `chunk-eb45e923eafe-00005-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_sh_mask.h`

This chunk is the tail of an AMDGPU MMHUB 9.3.0 register shift/mask header. It contains C preprocessor constants for extracting or composing bitfields in MMHUB VM, IOMMU, ATC, SR-IOV, XGMI, aperture, and performance-counter registers. There is no executable logic here; its role is ABI-like hardware register description used by driver code that programs GPU MMHUB registers.

Important symbols include repeated `VM_CONTEXT<n>_PAGE_TABLE_START_ADDR_*` and `VM_CONTEXT<n>_PAGE_TABLE_END_ADDR_*` masks for VM contexts 0-15. These define page-table start/end logical page numbers split into low 32 bits and high 4 bits. Performance counter definitions appear for `MC_VM_L2_PERFCOUNTER[0-7]_CFG`, `MC_VM_L2_PERFCOUNTER_{LO,HI}`, `MC_VM_L2_PERFCOUNTER_RSLT_CNTL`, and ATC equivalents `ATC_L2_PERFCOUNTER[0-1]_CFG`, `ATC_L2_PERFCOUNTER_{LO,HI}`, and `ATC_L2_PERFCOUNTER_RSLT_CNTL`.

The chunk also defines virtualization and address-space controls: `MC_VM_FB_SIZE_OFFSET_VF0` through `VF15` for per-virtual-function frame-buffer size/offset fields, `VM_PCIE_ATS_CNTL` and `VM_PCIE_ATS_CNTL_VF_*` for PCIe ATS/ATC enablement, `MC_SHARED_ACTIVE_FCN_ID`, `MC_SHARED_VIRT_RESET_REQ`, and `MC_VM_XGMI_GPUIOV_ENABLE` for PF/VF state. MARC relocation/configuration registers are represented by `MC_VM_MARC_BASE_*`, `MC_VM_MARC_RELOC_*`, and `MC_VM_MARC_LEN_*`, with enable/read-only bits in the low relocation registers.

Dependencies are purely preprocessor-level: consumers must include this header alongside the matching register-offset header for MMHUB 9.3.0. The constants use the conventional AMD register naming pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, which driver code can combine with helpers/macros for bitfield packing. The visible file closes with `#endif`, so this is inside an include guard begun outside the chunk.

Integration-wise, this header is a hardware contract layer. Higher-level AMDGPU code should not hard-code these bit positions; it should refer to these constants when programming MMHUB VM aperture ranges, page table bounds, IOMMU/ATS state, SR-IOV VF mappings, XGMI GPU IOV enablement, and MMHUB/ATC counters.

Risks are mostly correctness and drift risks. A wrong mask or shift can silently program the wrong hardware bit, affecting VM isolation, address translation, performance collection, or SR-IOV behavior. Repeated register families such as VF0-15 and context0-15 are especially prone to copy/paste errors. Many address fields are split across low/high registers and use page-number granularity, so callers must apply the same unit and alignment assumptions expected by the hardware.

Study notes: treat this as generated or hardware-spec-derived data, not hand-authored business logic. Look for consumers that pair `*_MASK` with `*_SHIFT` to understand actual register programming flows. Pay particular attention to fields controlling isolation or translation, such as `IOMMUEN`, `ATC_ENABLE`, `ENABLE_VF*`, `VF_FB_SIZE/OFFSET`, `MARC_ENABLE`, and VM context page-table bounds.
