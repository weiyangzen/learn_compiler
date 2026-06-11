# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_sh_mask.h`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_sh_mask.h/chunk-e333e5cf13c1-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_sh_mask.h/chunk-e333e5cf13c1-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_sh_mask.h/chunk-e333e5cf13c1-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_sh_mask.h/chunk-e333e5cf13c1-00004-of-00005_research.md` |
| 5 | 1048576-1111375 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_sh_mask.h/chunk-e333e5cf13c1-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-e333e5cf13c1-00001-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_sh_mask.h`

**Purpose:** Partial AMD GPU register bitfield header for MMHUB 2.3.0, specifically visible `mmhub_dagbdec` definitions. It provides C preprocessor constants for register field shifts and masks, used to compose or decode 32-bit MMIO register values.

**Important symbols/configuration:** The visible chunk defines repeated `__SHIFT` and `_MASK` pairs for `DAGB0_*` registers. Major groups include `DAGB0_RDCLI0` through `DAGB0_RDCLI30`, matching `DAGB0_WRCLI0` through `DAGB0_WRCLI30`, with common fields such as `VIRT_CHAN`, `CHECK_TLB_CREDIT`, `URG_HIGH`, `URG_LOW`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`. Control groups include read/write `*_CNTL`, `*_GMI_CNTL`, `*_ADDR_DAGB`, clock-gating controls `*_CGTT_CLK_CTRL`, per-VC controls `*_VC0_CNTL` through `*_VC7_CNTL`, credit controls, pending-status masks, and client packing registers for max burst/lazy timer values.

**Dependencies:** This chunk has no includes and exposes only macros under the include guard `_mmhub_2_3_0_SH_MASK_HEADER`. It depends implicitly on users knowing the corresponding register address definitions from other AMD ASIC register headers, but those files are not visible here.

**Integration role:** Code that programs AMD MMHUB/DAGB registers can use these masks and shifts with register read-modify-write helpers. The naming convention ties fields to hardware register names, allowing driver code to avoid hard-coded bit arithmetic when configuring read/write clients, virtual channels, bandwidth windows, credits, OSD limits, clock gating, and pending-status checks.

**Risks:** Values are hardware-contract constants; incorrect edits can silently corrupt MMIO programming. Many groups are highly repetitive, so copy/paste or generator errors are plausible and hard to spot manually. Masks use `L` suffix constants and assume 32-bit register layouts; callers must still shift values correctly and avoid passing values wider than the masked field. The supplied chunk ends mid-definition at `DAGB0_WR_TLB_CREDIT__TLB`, so this is not a complete file view.

**Study notes:** Treat this as generated ABI-like hardware description rather than algorithmic code. Useful patterns: `SHIFT` gives the starting bit, `MASK` gives the occupied bit range. Repeated client pack registers map eight 4-bit clients per 32-bit register. `RD` and `WR` sections mirror each other closely, which is important when comparing read-path and write-path MMHUB configuration.

### Chunk 2: `chunk-e333e5cf13c1-00002-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_sh_mask.h`

This chunk is part of an AMD GPU MMHUB 2.3.0 register bitfield header. It defines C preprocessor constants for register field shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. There is no executable logic here; the file is ABI/hardware-interface metadata used by driver code to compose, extract, and update MMIO register values.

Important visible areas:

- `DAGB0_*`: write/read credit, FIFO, pending, snoop override, delay, miscellaneous control, and performance counter bitfields.
- `MMEA0_DRAM_*`: DRAM client-to-group mapping, group-to-VC mapping, lazy request accumulation, CAM depth/reorder controls, burst limits, priority aging/queuing/fixed/urgency/quantization, and address normalization/decoding.
- `MMEA0_ADDRNORM*` and `MMEA0_ADDRDEC*`: address range validity, base/limit/offset fields, DRAM hole controls, channel/interleave config, bank/row/column/chip-select selection, address masks, hash controls, harvest and GECC adjustment fields.
- `MMEA0_IO_*`: IO-side client grouping, combine flush timers, burst limits, priority controls, urgency masking for client IDs 0-31, and quantization thresholds.
- `MMEA0_SDP_*`: SDP arbitration, priority, credits, tag/VC reserves, request control, miscellaneous arbitration/link manager behavior, and latency sampling fields.

Dependencies are implicit: these macros are meant to be included by AMDGPU/MMHUB implementation code alongside address-definition headers for the same IP block. The visible chunk only supplies field layout, not register addresses or helper functions. Driver code would typically combine these constants with read-modify-write helpers, e.g. masking a field and shifting a value into position.

Integration role: this file is part of the hardware register contract between the Linux AMDGPU driver and a specific ASIC/IP revision. Correct masks and shifts are critical for memory hub behavior: arbitration, address decoding, DRAM/IO routing, virtual channel credits, performance counters, and latency sampling.

Risks:

- The chunk begins mid-definition (`3__SHIFT`) and ends mid-line at `MMEA0_LATENCY_SAMPLING__SAMPLER1_VC_MASK`, so this is not a complete view of the file.
- Many repeated register families differ only by index or read/write side; copy-paste or generator errors would be hard to catch by inspection.
- Incorrect masks for address decoding, chip-select, hash, or harvest fields could cause severe memory routing bugs.
- Constants use `L` suffixes and 32-bit masks; consumers must avoid signedness surprises when using high-bit masks like `0x80000000L`.
- Reserved registers and full-width masks expose raw hardware state; writes should be constrained by higher-level driver logic.

Study notes:

- Treat this as generated register metadata, not handwritten driver behavior.
- Learn the naming hierarchy first: `DAGB0` appears to cover DAGB credit/FIFO/perf controls; `MMEA0` covers memory/IO arbitration and address decode; `SDP` covers request arbitration/credits.
- For any field write, pair the `*_MASK` with the matching `*__SHIFT`; several fields are packed at non-byte-aligned offsets.
- Repeated `CID0..CID31` maps use 2-bit group fields across two 32-bit registers.
- Priority and threshold registers commonly pack four groups into 3-bit, 4-bit, or 8-bit fields depending on purpose.

### Chunk 3: `chunk-e333e5cf13c1-00003-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_sh_mask.h`

Partial generated C header containing bit-field shift and mask macros for AMD MMHUB 2.3.0 registers. This chunk covers MMHUB memory/error/performance control blocks, power-control/deep-sleep blocks, L1/L2 TLB and cache controls, stream prefetch/range registers, and ATC L2 configuration. The file is data-only: no functions, types, storage, or executable logic are visible.

Important symbols are grouped by hardware register name, with paired `__SHIFT` and `__MASK` macros. Major visible groups include `MMEA0_*` performance counters, EDC/error injection/status, DSM controls, clock gating, address decode and priority overrides; `PCTL_*` power-gating/deep-sleep, RENG RAM/register-save controls, status, perf counters, and reserved fields; `MMMC_VM_MX_L1_*` L1 TLB status, perf counters, stream prefetch controls, stream start/end address pairs, invalidate and protection-fault status; `MMVM_L2_SAW_*` and `MMVM_L2_*` L2 cache, context, page-table, invalidate, dummy-page, and fault controls; and `MM_ATC_L2_*` ATC L2 cache/control/status/clock/SDP-port fields.

Dependencies are implicit: consumers need the matching register address header and AMDGPU register access helpers elsewhere. These macros are intended to be combined with read/modify/write helpers to compose 32-bit MMIO values, using the mask to clear/select a field and the shift to position values. Literal masks use `L` suffixes and are mostly 32-bit fields; several full-register fields use `0xFFFFFFFFL`.

Integration role is ABI/binary-tooling relevant because these constants encode the hardware-visible MMIO layout. Driver code, debug tooling, power-management paths, VM/TLB invalidation, fault handling, and performance counter setup can all depend on exact bit positions. The repeated indexed macros, such as `TLS0_CNTL0` through `TLS0_CNTL37` and corresponding start/end address registers, indicate table-like hardware programming without visible C arrays in this chunk.

Risks are primarily correctness and synchronization risks. A wrong mask or shift can silently program the wrong hardware bit, corrupt VM/cache behavior, break power-state transitions, or misreport faults/perf counters. Multi-bit fields must be bounded before shifting; the macros do not enforce value width. Some fields are status/clear/control bits in the same register, so careless read-modify-write may clear latched faults or trigger invalidations. The chunk starts and ends mid-file, so include guards, generation provenance, adjacent address definitions, and the remainder of `MMVM_L2_PROTECTION_FAULT_CNTL` are not visible here.

Study notes: treat this as generated hardware interface data, not hand-authored logic. Learn the naming convention first: `REGISTER__FIELD__SHIFT` gives bit offset, `REGISTER__FIELD_MASK` gives the positioned mask. Pay special attention to VM/TLB invalidation fields (`INVALIDATE_*`, `BUSY`, `CONTEXT_DOMAIN_BUSY`), protection fault status/address fields, and power/deep-sleep controls because those are likely to interact with driver ordering and polling logic.

### Chunk 4: `chunk-e333e5cf13c1-00004-of-00005`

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

### Chunk 5: `chunk-e333e5cf13c1-00005-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_sh_mask.h`

This chunk is a generated-style AMD GPU MMHUB register field header. It defines bit shifts and masks for MMHUB 2.3.0 virtual-memory invalidation engines and MML2 TLB status/performance-counter registers. The file is consumed as C preprocessor constants by low-level AMDGPU register programming code.

Important symbols visible here:

- `MMVM_INVALIDATE_ENG6_*` through `MMVM_INVALIDATE_ENG17_*`: repeated register field definitions for invalidation engines.
- Per engine register groups:
  - `*_SEM`: semaphore bit at shift `0x0`, mask `0x00000001L`.
  - `*_REQ`: invalidation request fields, including `PER_VMID_INVALIDATE_REQ`, `FLUSH_TYPE`, L2 PTE/PDE invalidation bits, L1 PTE invalidation, fault-address clear, logging, and 4K-only invalidation.
  - `*_ACK`: per-VMID acknowledgment bits and semaphore acknowledgment.
  - `*_ADDR_RANGE_LO32` / `*_ADDR_RANGE_HI32`: logical page address range encoding.
  - `*_RESERVE0/1/2`: full-width dummy masks.
- `MML2TLB_TLB0_STATUS_*`: status bits for TLB busy state and parity-error detection.
- `MML2TLB_PERFCOUNTER0_CFG` through `MML2TLB_PERFCOUNTER3_CFG`: performance counter selection, mode, enable, and clear fields.
- `MML2TLB_PERFCOUNTER_RSLT_CNTL_*`: shared result/control selector and trigger fields.
- `MML2TLB_PERFCOUNTER_LO/HI_*`: low/high counter result fields, with high word also carrying `COMPARE_VALUE`.

Dependencies are implicit: this header provides constants only and depends on C preprocessor inclusion by AMDGPU driver code. The visible chunk has no functions, structs, includes, or runtime logic. It ends with `#endif`, so the include guard or conditional wrapper is above the chunk and not visible.

Integration role: these macros are ABI/hardware-interface relevant. Driver code can compose register values using `*_SHIFT` and `*_MASK` rather than hard-coded bit numbers. The repeated invalidation-engine layout suggests software can address multiple hardware invalidation engines with identical field semantics, but engine register addresses are likely defined elsewhere.

Risks and gotchas:

- The first visible token is truncated: `LIDATE_ENG6_REQ__INVALIDATE_L2_PDE1_MASK`, so this chunk starts mid-definition/context.
- Because these are hardware register masks, incorrect edits can cause GPU VM invalidation, TLB flush, fault handling, or performance-counter programming bugs.
- The `L` suffix means these constants have type `long`; call sites should still be careful about 32-bit register writes and signedness.
- Large repeated macro blocks are prone to copy/paste drift. In the visible range, ENG7-ENG17 appear structurally consistent.
- Reserved/dummy masks are full-width, but visible code does not explain whether software should write them, preserve them, or ignore them.

Study notes: read this file alongside the corresponding register-offset header for `mmhub_2_3_0` and the AMDGPU MMHUB/GMC code that issues VM invalidation requests. The key pattern is request/ack/semaphore coordination per invalidation engine, plus optional address-range restriction through low/high logical page address fields.
