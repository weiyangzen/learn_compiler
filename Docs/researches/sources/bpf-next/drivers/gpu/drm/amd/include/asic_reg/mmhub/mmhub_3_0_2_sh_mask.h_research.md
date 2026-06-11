# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_2_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_2_sh_mask.h`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_2_sh_mask.h/chunk-e4d457edf7b1-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_2_sh_mask.h/chunk-e4d457edf7b1-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_2_sh_mask.h/chunk-e4d457edf7b1-00003-of-00004_research.md` |
| 4 | 786432-788918 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_2_sh_mask.h/chunk-e4d457edf7b1-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-e4d457edf7b1-00001-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_2_sh_mask.h`

This chunk is the beginning of an AMDGPU ASIC register bitfield header for MMHUB 3.0.2. It defines C preprocessor constants for register field shifts and masks, not executable logic. The visible address block is `mmhub_dagbdec`, covering DAGB0 read/write client arbitration, virtual channel, credit, bandwidth, pending-status, SDP, performance counter, and fatal-error status/control fields.

Important symbols are all `#define` macros following the AMD register convention:

- `REG__FIELD__SHIFT`: bit offset for a register field.
- `REG__FIELD_MASK`: bit mask for that field.
- Repeated client registers: `DAGB0_RDCLI0` through `DAGB0_RDCLI23`, and `DAGB0_WRCLI0` through `DAGB0_WRCLI23`, each exposing `VIRT_CHAN`, `CHECK_TLB_CREDIT`, urgency thresholds, max/min bandwidth, OSD limiter, and max OSD fields.
- Read/write DAGB controls: `DAGB0_RD_CNTL`, `DAGB0_WR_CNTL`, `*_IO_CNTL`, `*_GMI_CNTL`, `*_ADDR_DAGB`, `*_CGTT_CLK_CTRL`, and L1 TLB clock controls.
- Credit configuration: `DAGB0_RD_TLB_CREDIT`, `DAGB0_WR_TLB_CREDIT`, `DAGB0_RD_RDRET_CREDIT_CNTL`, `DAGB0_WR_DATA_CREDIT`, `DAGB0_WR_MISC_CREDIT`, FIFO credit control macros.
- Status and pending masks: many `*_PENDING__BUSY_MASK` definitions are full-width `0xFFFFFFFFL`, indicating per-client or per-bit busy tracking.
- SDP-related controls: `DAGB0_SDP_*` macros define bandwidth, priority override, VC mapping, enable, credits, tag/VC reserves, error status, request controls, arbitration, and misc behavior.
- Diagnostic/perf macros: `DAGB0_PERFCOUNTER_*`, `DAGB0_FIFO_EMPTY/FULL`, `DAGB0_*_CREDITS_FULL`.
- Fatal error reporting: `DAGB0_FATAL_ERROR_CNTL`, `CLEAR`, and `STATUS0` through visible start of `STATUS4`.

Dependencies are intentionally minimal: this header only needs the C preprocessor and include guard `_mmhub_3_0_2_SH_MASK_HEADER`. It depends conceptually on companion AMDGPU register address headers that name the registers themselves, but those are not visible in the chunk. Consumers would combine these masks/shifts with MMIO read/write helpers elsewhere in the driver.

Integration role: this file is part of generated or register-spec-derived AMDGPU hardware interface data. Driver code can use these macros to compose register values, extract field values, configure MMHUB/DAGB arbitration, tune bandwidth/credit behavior, enable or inspect performance counters, and decode fatal error status for MMHUB 3.0.2 hardware.

Risks and maintenance notes:

- The constants are hardware ABI: changing a shift or mask can silently misprogram GPU registers.
- Repetition across `RDCLI*` and `WRCLI*` makes copy/paste or generator errors hard to spot manually.
- Masks use `L` suffix and 32-bit-looking values; call sites should avoid signed-width surprises when mixing with wider integer types.
- Many fields span high bits such as `0x80000000L`; consumers should use unsigned-compatible operations where possible.
- The chunk ends mid-definition at `DAGB0_FATAL_ERROR_STATUS4__DROP_MA`, so this is an incomplete view of the file.

Study notes: treat this as a hardware register map, not business logic. The most useful way to read it is by register family: read path, write path, shared DAGB state, SDP path, performance counters, then fatal-error decode. For compiler or binary-tooling work, this file is mostly macro surface area: it affects preprocessing, symbol search, constant folding, and register-access code generation rather than runtime control flow.

### Chunk 2: `chunk-e4d457edf7b1-00002-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_2_sh_mask.h`

This chunk is a generated-style AMDGPU MMHUB register field header. It defines `#define` constants for bit shifts and masks used to pack, unpack, and update MMHUB 3.0.2 hardware registers. The visible content is purely preprocessor metadata: no functions, types, includes, or executable logic appear in this chunk.

Important symbol families visible here:

- `DAGB1_*`: register fields for DAGB read clients, bandwidth control, virtual-channel mapping, credits, pending/busy state, FIFOs, performance counters, SDP arbitration, error status, and clock-gating controls.
- `DAGB0_SDP_*`: tail of DAGB0 SDP fatal/status and latency/clock control fields.
- `PCTL_*`: MMHUB power/control fields, deep sleep controls, slice configuration, register-engine execution/RAM access, register-save ranges, status, reserved fields, and PCTL performance counters.
- `MMMC_VM_MX_L1_*`: L1 TLB status and L1 performance-counter configuration/result fields.
- `MMVM_L2_*`: L2 VM/TLB/cache controls, invalidate controls, protection fault controls/status/address registers, dummy page fault fields, and identity aperture/physical offset fields.

The dominant convention is paired `__SHIFT` and `__MASK` macros, for example `DAGB1_RDCLI0__VIRT_CHAN__SHIFT` with `DAGB1_RDCLI0__VIRT_CHAN_MASK`. Consumers are expected to use these with register read-modify-write helpers elsewhere in the AMDGPU driver. Masks are 32-bit constants with an `L` suffix, so callers need to be careful with integer promotion and register-width assumptions.

Integration role: this file is ABI/binary-tooling-relevant because these constants encode hardware register layouts. Driver code, debug tooling, register dumps, power management paths, MMU/TLB handling, and performance counter setup can all depend on exact bit positions. The visible `addressBlock` comments group fields by hardware block, such as `mmhub_pctldec`, `mmhub_l1tlb_mmvml1pfdec`, `mmhub_l1tlb_mmvml1pldec`, `mmhub_l1tlb_mmvml1prdec`, and `mmhub_mmutcl2_mmvml2pfdec`.

Dependencies are implicit rather than textual: this header depends on matching register-address definitions elsewhere, likely a companion offset header, and on AMDGPU register access macros that know how to apply these masks/shifts. The chunk itself introduces no include dependencies.

Risks:

- The chunk begins and ends mid-file; the first visible token appears truncated (`SK 0x00000040L`), and the final `MMVM_L2_CNTL4__MM_NONRT_IFIFO_ACTIVE_TRANSACTION_LIMIT__SHIFT` line is incomplete in the prompt.
- Any incorrect mask or shift would silently program the wrong hardware bits.
- Repeated register templates such as `DAGB1_RDCLI0` through `DAGB1_RDCLI23`, `DAGB1_RD_VC0_CNTL` through `VC5`, and slice-specific `PCTL_SLICE0/1_*` blocks are easy to copy-edit incorrectly.
- Some fields are control-sensitive: cache/TLB invalidation, protection fault handling, crash-on-fault bits, parity/error handling, clock gating, deep sleep, and register-engine execution can affect stability or fault recovery.

Study notes: read this as a hardware register schema, not as handwritten business logic. The key is to map each register group to its subsystem: DAGB for data/address gateway behavior and arbitration, SDP for system data path credits/errors/arbitration, PCTL for power and register-engine state, L1/L2 VM blocks for TLB/cache/fault behavior. When tracing usage, search for the base register names without `__SHIFT`/`_MASK`, then inspect how callers combine these constants in register writes.

### Chunk 3: `chunk-e4d457edf7b1-00003-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_2_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for MMHUB 3.0.2. It defines `#define` constants for register field shifts and masks, not executable logic. The visible region covers MM VM L2 controls, per-context VM configuration, invalidation engines, performance counters, PF/VF framebuffer aperture controls, and shared MMHUB address/aperture settings.

Important symbol groups include `MMVM_L2_*` for L2 cache behavior, parity controls, clock gating, bank selection, GCR, PTE cache dump, and PF/VF fragment sizing. `MMUTC_GPUVA_VMID_TRANSLATION_ASSIST_*` defines request/response bit layouts for GPU virtual-address translation assist, including VMID, VFID, permissions, client ID, response permissions, fragment size, snoop, TMZ, NACK, and ACK bits. `MMVM_CONTEXT0_CNTL` through `MMVM_CONTEXT15_CNTL` repeat the same VM context control layout: enable, page table depth/block size, retry behavior, and fault interrupt/default handling for range, dummy page, PDE0, valid, read, write, execute, and secure protection faults.

The invalidation area defines semaphores, requests, acknowledgements, and address ranges for engines `0` through `17`. Request masks include per-VMID invalidation, flush type, L2 PTE/PDE invalidation, L1 PTE invalidation, protection fault address clearing, request logging, and 4K-page-only invalidation. Address range fields split logical page ranges into low and high registers, with an `S_BIT` in the low half. This is likely consumed by driver code that programs TLB/cache invalidations by composing register values from these masks and shifts.

The chunk also defines per-context page table base, start, and end address registers for contexts `0` through `15`, with low 32-bit fields and high 4-bit or full 32-bit fields depending on the register. These constants are ABI-relevant at the hardware interface level: wrong masks or shifts would program GPU page tables, VM ranges, or invalidation commands incorrectly.

Performance counter definitions appear in `mmhub_mmutcl2_mmvml2pldec` and `mmhub_mmutcl2_mmvml2prdec` blocks. `MMMC_VM_L2_PERFCOUNTER*_CFG` covers counters `0` through `7`; `MMUTCL2_PERFCOUNTER*_CFG` covers counters `0` through `3`. Shared result-control registers provide counter selection, start/stop triggers, enable-any, clear-all, and stop-on-saturate. Counter result registers expose low 32-bit values plus high 16-bit values and compare fields.

PF/VF and aperture-related definitions include `MMMC_VM_FB_SIZE_OFFSET_VF0` through `VF15`, `MMMC_VM_FB_OFFSET`, framebuffer location base/top, AGP top/bottom/base, system aperture default/low/high addresses, cacheable DRAM ranges, local sysmem/FB ranges, and lock/noalloc controls. These are central to SR-IOV or virtual-function memory partitioning because each VF has size and offset fields packed into one register.

Dependencies are purely preprocessor-level: this header supplies constants to C driver code elsewhere. The visible chunk contains no includes, structs, functions, or inline helpers. Integration depends on matching companion register-address headers and AMDGPU register access helpers that use `*_MASK` and `*_SHIFT` pairs to construct MMIO values.

Risks are mostly generated-header correctness and copy/paste regularity. Many register families repeat across contexts, engines, counters, and VFs; a single wrong suffix, shift, or mask could be hard to detect in review. Constants use `L`-suffixed 32-bit masks, including high-bit masks such as `0x80000000L`; consumers should avoid signedness surprises when combining these values. Because this is a partial file view, surrounding include guards, generation metadata, and later field completion for `MMMC_VM_MX_L1_TLB_CNTL` are not visible here.

Study notes: read these definitions as hardware register schemas. Pattern-match register families first, then inspect the small number of fields that differ. For driver debugging, the most operationally important visible areas are VM context fault policy, invalidate engine request/ack flow, page table range/base programming, PF/VF framebuffer partitioning, and perf counter setup/result registers.

### Chunk 4: `chunk-e4d457edf7b1-00004-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_2_sh_mask.h`

This chunk is the tail of an AMDGPU ASIC register shift/mask header for MMHUB 3.0.2. It defines bit positions and masks for selected MMHUB/MMU translation-control registers, then closes the header guard.

Important visible symbols:

- `MMMC_VM_MX_L1_TLB_CNTL__ENABLE_ADVANCED_DRIVER_MODEL_MASK`
- `MMMC_VM_MX_L1_TLB_CNTL__ECO_BITS_MASK`
- `MMMC_VM_MX_L1_TLB_CNTL__MTYPE_MASK`
- `MMUTCL2_TRANSLATION_BYPASS_BY_VMID__TRANS_BYPASS_VMIDS__SHIFT`
- `MMUTCL2_TRANSLATION_BYPASS_BY_VMID__GPA_MODE_VMIDS__SHIFT`
- `MMUTCL2_TRANSLATION_BYPASS_BY_VMID__TRANS_BYPASS_VMIDS_MASK`
- `MMUTCL2_TRANSLATION_BYPASS_BY_VMID__GPA_MODE_VMIDS_MASK`
- `MMUTC_GPUVA_VMID_TRANSLATION_ASSIST_CNTL__ENABLE__SHIFT`
- `MMUTC_GPUVA_VMID_TRANSLATION_ASSIST_CNTL__ENABLE_MASK`
- `MMUTC_TRANSLATION_FAULT_CNTL0__DEFAULT_PHYSICAL_PAGE_ADDRESS_LSB__SHIFT`
- `MMUTC_TRANSLATION_FAULT_CNTL0__DEFAULT_PHYSICAL_PAGE_ADDRESS_LSB_MASK`
- `MMUTC_TRANSLATION_FAULT_CNTL1__DEFAULT_PHYSICAL_PAGE_ADDRESS_MSB__SHIFT`
- `MMUTC_TRANSLATION_FAULT_CNTL1__DEFAULT_IO__SHIFT`
- `MMUTC_TRANSLATION_FAULT_CNTL1__DEFAULT_SPA__SHIFT`
- `MMUTC_TRANSLATION_FAULT_CNTL1__DEFAULT_SNOOP__SHIFT`
- Corresponding `MMUTC_TRANSLATION_FAULT_CNTL1__..._MASK` constants

The definitions expose register field layout: VMID translation bypass uses lower 16 bits for bypass VMIDs and upper 16 bits for GPA-mode VMIDs; GPUVA VMID translation assist has a single enable bit; translation fault control splits a default physical page address into LSB and 4-bit MSB fields, with additional IO, SPA, and snoop flags.

Dependencies are purely preprocessor-level. This chunk defines constants only; consumers are expected to combine masks and shifts with register read/write helpers elsewhere in the AMD DRM driver. The visible comments indicate the address block `mmhub_mmutcl2_mmvml2pspdec`, tying these fields to MMHUB MMU/TCL2 translation and fault-handling configuration.

Integration role: this header is ABI/binary-tooling-relevant because incorrect masks or shifts would program GPU MMU registers incorrectly. It likely feeds low-level MMHUB setup paths that configure VMID behavior, GPU virtual address translation assistance, translation bypass, and default behavior on translation faults.

Risks:

- These constants must match the hardware specification exactly; off-by-one shifts or masks could silently corrupt MMU behavior.
- `L` suffixes make constants long integers, which is conventional here but consumers should still avoid signed-width surprises when composing 32-bit register values.
- Fault default physical address is split across two registers; callers must coordinate LSB/MSB fields consistently.
- This is a partial file view, so include guards, register address definitions, and related helper macros are not visible here.

Study notes: read these macros as field definitions, not behavior. The naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, which lets driver code construct values with mask/shift operations while keeping ASIC-specific layout isolated in generated-style headers.
