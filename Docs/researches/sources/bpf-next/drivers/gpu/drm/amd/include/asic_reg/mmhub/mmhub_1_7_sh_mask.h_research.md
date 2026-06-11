# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`
Chunk count: 14

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h/chunk-84b21e683fc3-00001-of-00014_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h/chunk-84b21e683fc3-00002-of-00014_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h/chunk-84b21e683fc3-00003-of-00014_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h/chunk-84b21e683fc3-00004-of-00014_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h/chunk-84b21e683fc3-00005-of-00014_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h/chunk-84b21e683fc3-00006-of-00014_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h/chunk-84b21e683fc3-00007-of-00014_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h/chunk-84b21e683fc3-00008-of-00014_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h/chunk-84b21e683fc3-00009-of-00014_research.md` |
| 10 | 2359296-2621440 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h/chunk-84b21e683fc3-00010-of-00014_research.md` |
| 11 | 2621440-2883584 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h/chunk-84b21e683fc3-00011-of-00014_research.md` |
| 12 | 2883584-3145728 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h/chunk-84b21e683fc3-00012-of-00014_research.md` |
| 13 | 3145728-3407872 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h/chunk-84b21e683fc3-00013-of-00014_research.md` |
| 14 | 3407872-3565054 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h/chunk-84b21e683fc3-00014-of-00014_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-84b21e683fc3-00001-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`

This chunk is a C preprocessor header defining bit shift and bit mask constants for AMD MMHUB 1.7 register fields. It is hardware-facing register metadata, not executable logic. The visible portion is guarded by `_mmhub_1_7_SH_MASK_HEADER` and uses AMD’s permissive MIT-style license.

Important symbol pattern:

- Every field is represented as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- The visible address blocks are `mmhub_dagb_dagbdec0` and the start of `mmhub_dagb_dagbdec1`.
- `DAGB0_*` dominates the first block; `DAGB1_*` begins later and mirrors many `DAGB0_*` layouts.
- Common client registers include `DAGB{0,1}_RDCLI0..15` and `DAGB0_WRCLI0..15`, with fields such as `VIRT_CHAN`, `CHECK_TLB_CREDIT`, `URG_HIGH`, `URG_LOW`, `MAX_BW`, `MIN_BW`, and `MAX_OSD`.
- Control/configuration registers include read/write `*_CNTL`, `*_GMI_CNTL`, `*_ADDR_DAGB`, `*_DATA_DAGB`, clock-gating controls, VC controls, TLB credit controls, FIFO status, fatal error status, and perf counter configuration.
- Full-width status/override fields use masks such as `0xFFFFFFFFL`; narrower packed fields use contiguous masks with explicit hex shifts.

Dependencies are purely preprocessor-level: this file defines constants and includes no other headers in the visible chunk. Its consumers are expected to combine these masks/shifts with MMIO register reads/writes elsewhere. The file likely pairs with an address-definition header, but that is not visible here and should not be assumed from this chunk alone.

Integration role: these definitions provide ABI-sensitive register field layouts for AMD GPU kernel driver code. Any driver code configuring MMHUB DAGB arbitration, virtual channels, credit limits, clock gating, fatal error reporting, or performance counters can use these constants to encode/decode register values consistently.

Risks and maintenance notes:

- Values are hardware contract data; a one-bit error can corrupt MMIO programming or diagnostics.
- Many blocks are mechanically repeated across clients, VCs, read/write paths, and DAGB instances, so copy/paste or generator errors are plausible.
- Masks include `L` suffixes and assume standard integer promotion behavior in C macros; call sites should use appropriately sized unsigned values when composing registers.
- The chunk ends mid-definition at `DAGB1_RD_VC1_CNTL`, so the complete file continues beyond the provided view.

Study notes: understand this file as a register map companion, not as algorithmic code. The main thing to learn is the naming convention: register name, field name, then either `SHIFT` or `MASK`. For usage, look for code that writes AMD registers by clearing a `*_MASK` and inserting `(value << *_SHIFT)`.

### Chunk 2: `chunk-84b21e683fc3-00002-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`

This chunk is a generated-style AMDGPU MMHUB register bitfield mask/shift header. It exposes preprocessor constants for MMHUB 1.7 DAGB register fields, mainly for `DAGB1` and the beginning of `DAGB2`. The file contains no executable logic; its role is to let C code compose, extract, and update hardware register fields using stable `*_SHIFT` and `*_MASK` names.

Important visible symbol families:

- `DAGB1_RD_VC*_CNTL` and `DAGB1_WR_VC*_CNTL`: virtual-channel credit and bandwidth controls for VC0-VC7, with fields such as `STOR_CREDIT`, `EA_CREDIT`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`.
- `DAGB1_RDCLI*` / `DAGB1_WRCLI*`: per-client read/write arbitration controls for clients 0-15. Common fields include `VIRT_CHAN`, `CHECK_TLB_CREDIT`, urgency thresholds, bandwidth windows, and OSD limits.
- `DAGB1_*_CNTL`, `*_GMI_CNTL`, `*_ADDR_DAGB`, `*_DATA_DAGB`: shared DAGB control registers for clock frequency, bandwidth windows, IO level override, jump-ahead behavior, self-init disable, and local identity via `WHOAMI`.
- `DAGB1_*_CGTT_CLK_CTRL`: clock-gating/light-sleep override fields for write path, L1 TLB write path, and ATCVM write path.
- `DAGB1_*_CREDIT*`: credit accounting for TLBs, read-return FIFO, write data bursts, OSD, atomics, IO/GMI/pool credits, and deadlock-related credits.
- `DAGB1_FATAL_ERROR_*`: fatal error filter, clear, and decoded status fields including validity, CID, address low/high, tag, VFID/VF state, IO/space/size/FED flags, op, snoop, invalidation, NACK, read-only, memlog, and EOP.
- `DAGB1_PERFCOUNTER*`: performance counter low/high data and counter configuration fields for counters 0-2 plus result control.
- `DAGB1_FIFO_EMPTY`, `DAGB1_FIFO_FULL`, `DAGB1_WR_CREDITS_FULL`, `DAGB1_RD_CREDITS_FULL`: status masks for FIFO/credit fullness or emptiness.
- `DAGB2_*`: starts a second address block, `mmhub_dagb_dagbdec2`, mirroring many `DAGB1` read/write client, VC, credit, DAGB, and clock-control definitions.

Dependencies are purely preprocessor-level. Downstream AMDGPU MMHUB code can include this header alongside register-address headers and use these names with MMIO read/write helpers. The visible constants assume 32-bit register fields; masks use `L` suffixes and occupy standard bit slices such as 4-bit nibbles, 5/6/7/8-bit credit fields, and full-register `0xFFFFFFFFL` busy masks.

Integration-wise, this header is ABI/binary-tooling relevant because the numeric masks and shifts encode the hardware programming interface. Any driver code that programs MMHUB arbitration, credit limits, clock gating, error reporting, or performance counters depends on these values matching the ASIC register specification exactly.

Risks and cautions:

- The file is highly repetitive; copy/paste or generator errors can silently misprogram hardware while still compiling.
- `DAGB1` and `DAGB2` families look structurally mirrored, but consumers should not assume every field exists or is identical outside the visible chunk.
- Full-register busy/enable masks such as `*_PENDING__BUSY_MASK` and snoop override masks affect all client bits and should be handled carefully.
- Reserved fields such as `DAGB1_RESERVE*` and broad `RESERVE_MASK` definitions should not be treated as safe writable fields without the hardware spec.
- This is a partial chunk, beginning mid-definition and ending inside `DAGB2_WR_OUTPUT_DAGB_MAX_BURST`; file-level guards, includes, address constants, and later register fields are not visible here.

Study notes: read the macro names as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Most client arrays are manually unrolled: clients `0-15` and VCs `0-7` are represented as distinct macro prefixes rather than indexed data. When studying users of this header, look for helper macros that combine a value with `FIELD__SHIFT` and `FIELD_MASK`, and verify whether writes preserve unrelated bits with read-modify-write semantics.

### Chunk 3: `chunk-84b21e683fc3-00003-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`

Partial autogenerated-style AMDGPU register bitfield header for MMHUB 1.7. This chunk defines `#define` shift and mask constants for DAGB2 and DAGB3 register fields, used by driver code to pack, unpack, and update MMHUB DAGB register values without hard-coded bit arithmetic.

Important visible symbol groups:

- `DAGB2_*`: completes/continues DAGB2 write-side definitions, including WR DAGB burst/lazy timers, clock-gating controls, address/data DAGB client fields, virtual-channel controls, credit controls, snoop overrides, pending/busy status registers, fatal error status, FIFO/full status, perf counters, and L1TLB register read/write control.
- `DAGB3_*`: begins `addressBlock: mmhub_dagb_dagbdec3`, with parallel read and write client configuration for `RDCLI0..15` and `WRCLI0..15`, read/write DAGB controls, GMI controls, clock-gating controls, address/data client burst and lazy timer fields, VC controls, credit controls, pending status, misc controls, and fatal error reporting.
- Common field naming convention is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. Register comments like `//DAGB3_RDCLI0` delimit a field set.
- Repeated client and VC layouts use predictable bit packing: 4-bit nibbles for many `VC0..VC7` or `CLIENT0..15` max-burst/lazy-timer fields, 5/6/8-bit credit fields where applicable, and single-bit control flags.

Dependencies are implicit C preprocessor usage only. The header provides constants, not functions or types. It likely integrates with AMDGPU register access helpers elsewhere that combine these masks/shifts with MMIO register addresses from companion headers. No includes or local dependencies are visible in this chunk.

Integration role: this is hardware ABI/binary-tooling-relevant source. The numeric masks encode the MMHUB 1.7 register layout expected by the kernel driver and firmware-facing hardware programming paths. Any consumer must treat these values as hardware contract data, especially for clock gating, TLB credit, bandwidth arbitration, error-status decoding, and perf counter configuration.

Risks and caveats:

- The chunk starts mid-definition and ends truncated at `DAGB3_FATAL_ERROR_STATUS3__NACK_MASK`, so file guards, includes, full DAGB2 context, and the remainder of DAGB3 fatal-error fields are unavailable.
- Because many register families are near-identical, copy/paste or generation errors would be hard to spot manually; validation should compare against the ASIC register source/spec.
- Masks with `0xFFFFFFFFL` represent whole-register fields such as pending/busy bitmaps or snoop override maps; accidental signed interpretation in non-C tooling could matter.
- Reserved fields like `DAGB2_RESERVE*` and broad masks should not be repurposed without hardware documentation.

Study notes: read the macros by register block, not linearly. `RDCLI/WRCLI` configure per-client virtual channel, urgency, bandwidth, and outstanding request limiting. `*_CNTL`, `*_CNTL_MISC`, and `*_CNTL_MISC2` hold global arbitration/credit/clock-gating behavior. `*_FATAL_ERROR_STATUS0..3` split error metadata across registers: validity/client/address low, address high, tag/VF/space/IO/size, and operation/snoop/NACK-style status bits.

### Chunk 4: `chunk-84b21e683fc3-00004-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for MMHUB 1.7 DAGB blocks. It defines `#define` constants for register field shifts and masks, used by driver code to compose, extract, and update hardware register values without hard-coded bit arithmetic.

Important visible symbols are mostly for `DAGB4_*`, with the tail of `DAGB3_*` and the start of `DAGB5_*`. The `DAGB4` block is broad: `RDCLI0` through `RDCLI15` and `WRCLI0` through `WRCLI15` define per-client virtual channel, TLB credit checking, urgency thresholds, bandwidth limits, and outstanding-data limits. `DAGB4_RD_CNTL` / `DAGB4_WR_CNTL`, `*_GMI_CNTL`, `*_ADDR_DAGB`, `*_DATA_DAGB`, `*_VC*_CNTL`, and `*_CNTL_MISC*` expose shared arbitration, credit, remap, clock-gating, and control fields. Diagnostic/status groups include FIFO fullness/emptiness, pending masks, fatal error status registers, and performance counter configuration/result controls.

The constants follow a strict naming convention: `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Masks are 32-bit register masks with an `L` suffix, and fields are packed at fixed bit positions. Repeated layouts are evident across read/write paths and across DAGB instances: `DAGB4_*` mirrors the trailing `DAGB3_*` performance/error/L1TLB definitions and the beginning of `DAGB5_*`.

Dependencies are implicit C preprocessor consumers elsewhere in the AMDGPU driver. This file itself has no functions, structs, includes, or runtime logic in the visible chunk. Its integration role is ABI/hardware-facing: register definitions must match the ASIC register specification exactly, because downstream register programming depends on these bit positions.

Primary risks are silent hardware misconfiguration from incorrect masks/shifts, copy/paste drift between similar DAGB instances, and accidental writes into reserved bits such as `DAGB4_L1TLB_REG_RW__RESERVE_MASK` or `DAGB4_RESERVE*`. The chunk begins and ends mid-file, with the final visible `DAGB5_RD_ADDR_DAGB_MAX_BURST0__CLIENT7_MASK` line truncated, so completeness cannot be assessed from this view.

Study notes: treat this as generated register metadata, not hand-authored logic. Look for paired address files if studying actual register offsets, because this `_sh_mask.h` chunk only provides bitfield layout. When tracing behavior, search for these macros in driver code that writes MMHUB/DAGB registers, especially performance counters, fatal-error handling, credit tuning, and clock-gating setup.

### Chunk 5: `chunk-84b21e683fc3-00005-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`

Partial view of an AMDGPU MMHUB 1.7 register bitfield header. This chunk is generated-style C preprocessor data: `#define` constants for register field shifts and masks, not executable logic. It supports low-level MMIO programming by giving driver code stable names for packing, extracting, and updating hardware register fields.

Important symbol families visible:

- `DAGB5_*`: fields for DAGB5 read/write arbitration, virtual channels, client credits, bandwidth windows, lazy timers, OSD limits, TLB credits, pending/busy status, snoop override, fatal error status, FIFO/credit fullness, perf counters, and L1TLB register controls.
- `DAGB5_WRCLI0` through `DAGB5_WRCLI15`: repeated per-write-client configuration with `VIRT_CHAN`, `CHECK_TLB_CREDIT`, urgency thresholds, max/min bandwidth controls, and max outstanding request fields.
- `DAGB5_RD_VC0_CNTL` through `DAGB5_RD_VC7_CNTL` and `DAGB5_WR_VC0_CNTL` through `DAGB5_WR_VC7_CNTL`: repeated virtual-channel credit and bandwidth limiter fields.
- `MMEA0_*`: begins an `addressBlock: mmhub_ea_mmeadec0` section covering DRAM/GMI client-to-group maps, group-to-VC maps, lazy request accumulation, CAM controls, page burst limits, priority aging/queuing/fixed/urgency policies, urgency masking, and address normalization base/limit/offset/hole registers.
- Address normalization fields such as `MMEA0_ADDRNORM_BASE_ADDR*__BASE_ADDR_MASK`, `LIMIT_ADDR_MASK`, `DST_FABRIC_ID_MASK`, interleave controls, legacy MMIO hole enable, and DRAM/GMI hole control fields describe fabric address range routing metadata.

Dependencies are implicit: consumers are AMDGPU DRM/MMHUB code that includes this header alongside matching register address headers. The constants use Linux-kernel-compatible C macros and 32-bit `L`-suffixed mask literals. There are no functions, structs, includes, or compile-time checks visible in this chunk.

Integration role: this file is part of the ASIC register ABI between the kernel driver and AMD GPU hardware. Runtime code likely combines these masks/shifts with register read-modify-write helpers to program arbitration, memory routing, performance counters, error reporting, and address decode behavior for MMHUB 1.7. The regular naming scheme lets higher-level driver code avoid hard-coded bit positions.

Risks:

- Any incorrect mask or shift can silently program the wrong hardware bits, causing memory routing errors, hangs, false error reporting, or broken performance tuning.
- Many repeated blocks differ only by index or subsystem prefix; copy/generated-data errors are hard to spot manually.
- Several fields consume high bits, including full-register masks like `0xFFFFFFFFL`; signedness assumptions should be avoided in consuming code.
- This is a partial chunk, so include guards, provenance comments, register addresses, and nearby related definitions are not visible.

Study notes:

- Treat each macro pair as `FIELD__SHIFT` plus `FIELD_MASK`; values should be written as `(value << SHIFT) & MASK`.
- DAGB5 appears focused on data/address gateway arbitration and credit accounting for read/write clients and virtual channels.
- MMEA0 appears focused on memory fabric decode and priority policy for DRAM and GMI paths.
- Repetition is structural: client maps pack 16 2-bit CIDs per register; VC maps pack 3-bit group VC selections; quantum/page thresholds often pack four 8-bit fields.

### Chunk 6: `chunk-84b21e683fc3-00006-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register field mask/shift header for MMHUB 1.7, specifically covering parts of the MMEA0 and beginning of MMEA1 register blocks. It defines preprocessor constants only: no functions, structs, includes, or executable logic are visible.

Important symbols are organized by register comment headers such as `MMEA0_ADDRDEC_BANK_CFG`, `MMEA0_SDP_ARB_FINAL`, `MMEA0_ERR_STATUS`, and `MMEA1_DRAM_RD_CLI2GRP_MAP0`. Each field normally has paired macros:

- `...__FIELD__SHIFT`: bit offset within a 32-bit register.
- `...__FIELD_MASK`: bit mask for extracting or setting that field.

The visible MMEA0 coverage includes address normalization/decoding, DRAM/GMI channel configuration, chip-select base/mask/config/select registers, IO client-to-group mapping, priority/urgency/quantum controls, SDP arbitration and credit controls, latency sampling, performance counters, EDC counters/modes, DSM/error-injection controls, clock gating controls, error status, and miscellaneous arbitration/link-manager controls. MMEA1 begins with a new `addressBlock: mmhub_ea_mmeadec1` and repeats similar DRAM/GMI read/write client grouping and arbitration/priority configuration patterns.

Dependencies are implicit: downstream AMDGPU code can include this header with register-offset headers and helper macros to construct MMIO register values. The file itself depends only on the C preprocessor. The `L` suffix on constants makes many masks `long` constants, which is typical for these generated ASIC headers.

Integration role: this header is ABI/binary-tooling-relevant because the masks and shifts encode hardware register layout. Any driver code programming MMHUB arbitration, memory address decoding, performance counters, EDC/error handling, or clock gating relies on these constants matching the silicon spec exactly.

Risks and gotchas:

- Manual edits are high risk; one incorrect mask or shift can silently program the wrong hardware bits.
- Many registers are repetitive across `ADDRDEC0/1/2`, `CS01/CS23`, DRAM/GMI, read/write, and MMEA0/MMEA1, so copy/paste mistakes are hard to spot visually.
- Some comment headers have no field macros in this chunk, such as `MMEA0_ADDRNORMDRAM_GLOBAL_CNTL`, `MMEA0_ADDRNORMGMI_GLOBAL_CNTL`, `MMEA0_DSM_CNTLB`, and `MMEA0_DSM_CNTL2B`; the chunk alone does not show whether these are intentionally empty or defined elsewhere.
- The chunk starts and ends mid-file, so include guards, license text, earlier MMEA0 definitions, later MMEA1 definitions, and any register address definitions are not visible here.

Study notes: read macro names as `BLOCK_REGISTER__FIELD_{SHIFT,MASK}`. For setting a field, consumers typically clear with `~MASK`, then OR `(value << SHIFT) & MASK`. The main conceptual areas are memory address decoding, request grouping/prioritization, arbitration limits, virtual-channel credits, performance/error counters, and hardware error injection/status handling.

### Chunk 7: `chunk-84b21e683fc3-00007-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`

**Purpose:** Partial view of an AMDGPU MMHUB 1.7 register shift/mask header. It defines C preprocessor constants for packing and extracting bitfields in 32-bit MMHUB-related hardware registers. The visible chunk is declarative only: no functions, structs, includes, or executable logic.

**Important symbols/configuration:** The chunk is dominated by `#define` pairs following the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Visible register groups include `MMEA1_GMI_*`, `MMEA1_IO_*`, `MMEA1_ADDRNORM*`, `MMEA1_ADDRDEC*`, `MMEA1_SDP_*`, `MMEA1_PERFCOUNTER*`, `MMEA1_EDC_*`, and `MMEA1_DSM_*`. These cover GMI/IO client-to-group maps, group-to-VC maps, lazy request accumulation, CAM/reorder controls, priority aging/queuing/fixed/urgency controls, address normalization and decoding, arbitration, credits, latency sampling, perf counters, EDC counts, and DSM/error-injection controls.

**Dependencies:** This chunk has no visible include dependencies. Its consumers are expected to be C code or other headers that program AMD MMHUB registers using these symbolic constants. The constants use `L`-suffixed 32-bit-looking masks such as `0xFFFFFFFFL`, `0x80000000L`, and packed field masks.

**Integration role:** This file is ABI/binary-tooling relevant because the constants encode hardware register layouts. Driver code can use the `SHIFT` values and `MASK` values to compose MMIO register writes or decode reads without hard-coding bit positions. Naming indicates the `MMEA1` instance and separates DRAM, GMI, IO, SDP, address normalization, address decode, performance, EDC, and DSM control surfaces.

**Risks:** Correctness depends entirely on the generated mask/shift values matching the hardware spec. A one-bit error can silently misprogram hardware arbitration, address decode, performance counters, or error-injection behavior. The visible chunk starts mid-context and ends mid-definition at `MMEA1_DSM_CNTL2__GMIWR_DATAMEM_ENABLE_ERROR_INJECT_MASK`, so this excerpt alone is not syntactically complete. Because the masks use `long` literals, consumers should avoid assumptions about signedness/width in expressions, especially around high-bit masks like `0x80000000L`.

**Study notes:** Treat this as generated register metadata, not hand-written control flow. Useful patterns: 2-bit client group fields packed across 32 CIDs, 3-bit group priority/VC fields, 4-bit address selection fields, 8-bit threshold/limit fields, and single-bit enable/mode flags. Address normalization registers expose base/limit/offset fields shifted at `0xc`, while address decode blocks repeat for `ADDRDEC0`, `ADDRDEC1`, and `ADDRDEC2` with CS/SECCS variants.

### Chunk 8: `chunk-84b21e683fc3-00008-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`

This chunk is a partial view of an AMD GPU MMHUB 1.7 register shift/mask header. It defines C preprocessor constants for bit positions (`__SHIFT`) and bit masks (`_MASK`) used to encode or decode 32-bit MMHUB register fields. The visible content is data-only: no functions, structs, includes, or executable logic.

Important symbol groups include `MMEA1_*` late-register fields and a large `mmhub_ea_mmeadec2` address block for `MMEA2_*`. `MMEA1_*` covers error injection/control (`DSM_CNTL2A`), clock gating (`CGTT_CLK_CTRL`), EDC/error status (`EDC_MODE`, `ERR_STATUS`, `EDC_CNT3`), request blocking/arbitration (`MISC2`), address decode channel selection, and always-on link manager controls. `MMEA2_*` covers DRAM/GMI/IO client-to-group maps, group-to-VC maps, lazy accumulation controls, CAM depth/reorder controls, burst limits, priority aging/queuing/fixed/urgency coefficients, urgency masking by client ID, address normalization base/limit/offset/megabase registers, DRAM/GMI hole controls, non-power-of-two channel config, bank/address decode configuration, harvest forcing bits, chip-select base/mask/config/select fields, column selectors, and row-map selectors.

The dependency model is macro-based. Consumers are expected to combine these constants with register read/write helpers elsewhere, typically by clearing with `_MASK`, shifting values by `__SHIFT`, and writing MMIO register values. The header itself depends on exact hardware register layout; it has no local type safety or validation.

Integration role is ABI/binary-tooling relevant because these constants encode the hardware-visible bit layout for AMDGPU MMHUB programming. Any mismatch between mask, shift, and actual silicon documentation can cause incorrect memory routing, QoS arbitration, error reporting, or address normalization. The repeated families for DRAM, GMI, and IO suggest generated register definitions used across initialization, diagnostics, power/error handling, and low-level memory fabric setup.

Risks are mostly mechanical and hardware-facing. Many fields repeat with small name differences, so copy/paste or generator errors are hard to spot. Masks such as `0xFFFFFFFEL`, `0xFFFFF000L`, and high-bit masks like `0x80000000L` require unsigned-aware handling by consumers. Some register comments have no visible field macros in this chunk, such as `MMEA1_DSM_CNTL2B`, `MMEA2_ADDRNORMDRAM_GLOBAL_CNTL`, and `MMEA2_ADDRNORMGMI_GLOBAL_CNTL`, which may indicate empty/reserved registers or definitions outside the chunk. The provided chunk starts and ends mid-file, with the final token truncated at `#define MMEA2_I`, so completeness cannot be assessed from this view.

Study notes: recognize the naming convention as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Client/group map registers pack 16 two-bit client group selectors per 32-bit register. Priority coefficients commonly use 3-bit fields per group. Address normalization base/limit fields use low control bits plus high address fields shifted at bit 12. Address decode selectors pack bank/column/row mapping nibbles across 32-bit registers.

### Chunk 9: `chunk-84b21e683fc3-00009-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`

This chunk is a generated-style AMDGPU MMHUB register bitfield header. It defines `#define` constants for register field shifts and masks, primarily for MMHUB MMEA2 and MMEA3 address-decoder/arbitration blocks. The symbols are not executable logic; they are compile-time ABI-facing register layout definitions used by C driver code to compose, mask, extract, and update MMIO register values.

Important symbol groups visible here:

- `MMEA2_*`: late part of the `mmhub_ea_mmeadec2` block, covering IO priority urgency masking, read/write priority quantization, SDP arbitration, credit/tag reserves, request control, misc controls, latency sampling, perf counters, EDC status/counting, error injection controls, clock gating, error status, and address-decoder selection.
- `MMEA3_*`: beginning of `addressBlock: mmhub_ea_mmeadec3`, covering DRAM/GMI read/write client-to-group maps, group-to-VC maps, lazy request accumulation, CAM controls, page burst limits, priority aging/queuing/fixed/urgency controls, urgency masking, address normalization ranges, DRAM/GMI hole controls, NP2 channel config, address decoder bank/misc/harvest config, and repeated chip-select address decode layouts for `ADDRDEC0`, `ADDRDEC1`, and the start of `ADDRDEC2`.
- Naming convention is consistent: `REGISTER__FIELD__SHIFT` gives the bit offset, and `REGISTER__FIELD_MASK` gives the field mask. Most registers are 32-bit, with masks using `L` suffix constants.

Dependencies and integration role: this header is consumed by AMD DRM driver code together with matching register offset headers. Code that programs MMHUB must combine these masks/shifts with register addresses, usually through helper macros or direct bit operations. These definitions are hardware contract data: correctness depends on matching the exact MMHUB 1.7 ASIC register specification.

Risks and correctness concerns:

- The chunk begins in the middle of a prior definition (`O_WR_PRI_URGENCY_MASKING__CID31_MASK__SHIFT`) and ends mid-definition (`MMEA3_ADDRDEC2_BASE_ADDR_SECCS1...`), so file-level guards, includes, and full register coverage are not visible.
- Any typo in a shift or mask silently corrupts hardware programming. Repeated patterns reduce readability but also make copy/paste mistakes hard to spot.
- Fields using full high bits such as `0x80000000L`, `0xF0000000L`, and `0xFFFFFFFEL` should be handled with unsigned-width care in consumers to avoid sign-extension or signed-comparison surprises.
- Empty comment markers such as `//MMEA2_DSM_CNTLB` and `//MMEA2_DSM_CNTL2B` indicate registers with no visible fields in this chunk, or omitted/generated empty definitions; consumers must not assume field availability from the comment alone.
- Many MMEA3 sections duplicate layouts across DRAM/GMI, read/write, CS01/CS23, and ADDRDEC instances. Consumers should prefer existing helper macros or table-driven programming if present elsewhere, rather than hand-encoding parallel register writes.

Study notes: read this as a register schema, not normal C logic. The key concepts are client IDs (`CID0..CID31`) mapped into priority groups, groups mapped into virtual channels (`VC0..VC7`), arbitration/priority knobs for DRAM/GMI/IO paths, and address normalization/decoding fields that describe memory range routing and chip-select geometry. For debugging MMHUB behavior, these masks are the authoritative local names to search for in driver initialization, power-management, RAS/EDC, and performance counter code.

### Chunk 10: `chunk-84b21e683fc3-00010-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header. It contains only C preprocessor constants: `__SHIFT` and `_MASK` definitions for MMHUB MMEA3/MMEA4 registers. There are no functions, types, includes, or executable logic visible here. The file’s role is hardware ABI support: C driver code can compose, update, or decode 32-bit MMIO register fields without hardcoding bit positions.

Important symbol groups visible:

- `MMEA3_ADDRDEC2_*`: address decoder base, mask, config, bank/row/column select, and rank-map select fields for chip-select pairs `CS01`, `CS23`, and secure CS variants.
- `MMEA3_ADDRNORM*`: normalized DRAM/GMI addressing controls, masking, and mega-control address fields.
- `MMEA3_IO_*`: IO read/write client-to-group maps for CID 0-31, combine flush timers, group burst limits, priority aging/queuing/fixed/urgency controls, urgency masks, and priority quantization thresholds.
- `MMEA3_SDP_*`: SDP arbitration, final arbitration limits, read-only VC flags, DRAM/GMI/IO priorities, credits, tag reserves, VC credit reserves, and request controls.
- `MMEA3_EDC*`, `MMEA3_DSM*`, `MMEA3_ERR_STATUS`: error-detection counters, error injection/test controls, EDC mode, fatal/error status, and interrupt/busy behavior bits.
- `MMEA3_CGTT_CLK_CTRL`, `MMEA3_MISC`, `MMEA3_MISC2`, `MMEA3_MISC_AON`: clock gating, arbitration policy, link manager, request blocking, and always-on miscellaneous controls.
- `MMEA4_*`: begins `addressBlock: mmhub_ea_mmeadec4`, repeating a similar structure for MMEA4, split across DRAM and GMI read/write paths: client-to-group maps, group-to-VC maps, lazy accumulation, CAM control, page burst limits, priority coefficients, urgency masking, quantization thresholds, and normalized address range registers.

Dependencies are implicit rather than textual. Consumers must include this header and use the constants with register read/write helpers elsewhere. The naming convention pairs each register field with a shift and mask, for example `MMEA4_ADDRNORM_BASE_ADDR0__BASE_ADDR__SHIFT` plus `MMEA4_ADDRNORM_BASE_ADDR0__BASE_ADDR_MASK`. The visible chunk does not show register offsets, helper macros, or the code that applies these masks.

Integration-wise, this header is a low-level contract between the AMD DRM driver and MMHUB 1.7 hardware. The constants likely feed initialization, diagnostics, performance counter setup, address decoding, arbitration tuning, and error handling paths. Because the values encode actual hardware bit layouts, they are ABI/binary-tooling relevant even though they are “just” macros.

Risks and gotchas:

- Exact mask/shift values are critical; a one-bit error can silently program the wrong hardware field.
- The chunk starts mid-definition, so nearby context such as include guards or earlier MMEA3 definitions is unavailable.
- Many patterns are repetitive but not identical; for example GMI CAM control adds `PAGEBASED_CHAINING`, while DRAM CAM control shown here does not.
- Some fields look side-effectful, such as `CLEAR`, `CLEAR_ALL`, `CLEAR_ERROR_STATUS`, `ENABLE_ERROR_INJECT`, and request blocking controls. Driver writes must preserve unrelated bits carefully.
- Masks use `L`-suffixed constants; users should be aware of C integer width/sign behavior when combining with wider register types.

Study notes: read these definitions by register family first, then by repeated field layout. CID maps pack sixteen 2-bit groups per 32-bit register. Group priority/urgency coefficients are typically 3-bit fields. Threshold and burst registers often pack four 8-bit values. Address normalization base/limit registers use low control bits plus high address fields starting at bit `0xc`. This regularity makes the file easy to scan, but also easy to mis-edit mechanically.

### Chunk 11: `chunk-84b21e683fc3-00011-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`

This chunk is a pure register-field mask header for MMHUB 1.7, specifically a large `MMEA4_*` block and the start of `MMEA5_*`. It defines `__SHIFT` and `__MASK` macros for bitfield packing/unpacking; there is no executable logic here.

**Purpose**
- Encodes hardware register layouts for MMHUB address normalization, address decode, arbitration, QoS/priority, performance counters, EDC/DSM error handling, and clock/error misc control.
- Serves as ABI-stable glue between driver register writes/reads and the actual hardware bit layout.

**Important symbols / configuration**
- Address normalization and decode:
  - `MMEA4_ADDRNORM_*` covers megabase/megalimit, DRAM/GMI holes, NP2 channel config, bank config, masking, and global control.
  - `MMEA4_ADDRDEC*_*` repeats per decoder/channel slice (`ADDRDEC0`, `ADDRDEC1`, `ADDRDEC2`) with CS/SECCS base addresses, masks, row/col/bank selectors, RM selectors, and channel bit selection.
  - `MMEA4_ADDRDEC_SELECT` selects DRAM/GMI address-decoder channel ranges.
- IO client grouping and QoS:
  - `MMEA4_IO_{RD,WR}_CLI2GRP_MAP{0,1}` map CIDs 0..31 into 4 groups.
  - `MMEA4_IO_*_PRI_{AGE,QUEUING,FIXED,URGENCY}` and `*_QUANT_PRI{1,2,3}` tune arbitration policy per group.
  - `MMEA4_IO_*_URGENCY_MASKING` masks urgency by CID.
- SDP arbitration / credits:
  - `MMEA4_SDP_ARB_{DRAM,GMI,FINAL}`, `MMEA4_SDP_{DRAM,GMI,IO}_PRIORITY`, `MMEA4_SDP_CREDITS`, `MMEA4_SDP_TAG_RESERVE*`, `MMEA4_SDP_VC{C,D}_RESERVE*`, `MMEA4_SDP_REQ_CNTL`.
- Reliability / debug:
  - `MMEA4_EDC_CNT{,2,3}`, `MMEA4_DSM_CNTL*`, `MMEA4_ERR_STATUS`, `MMEA4_EDC_MODE`.
  - `MMEA4_PERFCOUNTER*` and `MMEA4_LATENCY_SAMPLING` expose perf/telemetry controls.
- New address block start:
  - Comment `addressBlock: mmhub_ea_mmeadec5` introduces `MMEA5_*`, beginning with separate DRAM/GMI RD/WR client-group maps and DRAM-side lazy/CAM/priority controls.

**Dependencies**
- No code-level dependencies beyond C preprocessor inclusion.
- Semantically depends on callers using the matching register addresses and MMHUB 1.7 register programming model; these macros alone do not identify register offsets.

**Integration role**
- Intended for low-level AMDGPU/MMHUB code that composes register values via bit shifts and masks.
- The repeated naming scheme suggests direct use in `REG_SET_FIELD`-style helpers or equivalent manual bitfield assembly when programming memory decode and arbitration hardware.

**Risks**
- Very high copy/paste risk: long repeated macro families (`ADDRDEC0/1/2`, `CS01/CS23`, `SECCS`, `MMEA4` vs `MMEA5`) make wrong-register or wrong-generation usage easy.
- Hardware programming is brittle: any mismatch between `__SHIFT` and `__MASK` use will silently corrupt register values.
- Mixed DRAM/GMI and RD/WR policy registers are structurally similar; mis-targeting one path could create hard-to-debug QoS or routing bugs.
- This chunk ends mid-`MMEA5_GMI_RD_CLI2GRP_MAP1`, so the `MMEA5` block is only partially visible here.

**Study notes**
- Read this as register taxonomy, not algorithmic code.
- Start with the `ADDRNORM`/`ADDRDEC` families to understand address routing, then the `IO_*` / `SDP_*` families for arbitration, then `EDC` / `DSM` / `ERR_STATUS` for reliability features.
- The strongest pattern in this chunk is duplicated field layouts across units/generations; once one register family is understood, neighboring families are mostly structural variants.

### Chunk 12: `chunk-84b21e683fc3-00012-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield header for MMHUB 1.7. It defines `#define` constants for register field shifts and masks, mainly for MMEA5 memory/interface arbitration, address normalization/decoding, priority, performance counters, and EDC/DSM diagnostic controls. There is no executable logic here; the file is consumed by driver code that constructs or decodes MMIO register values.

Important symbol families visible:

- `MMEA5_GMI_*`: GMI read/write client-to-group maps, group-to-VC maps, lazy request accumulation, CAM controls, page burst limits, priority aging/queuing/fixed/urgency coefficients, urgency masking, and quantization thresholds.
- `MMEA5_ADDRNORM*`: address normalization base/limit/offset/megabase/megalimit registers, DRAM/GMI hole controls, NP2 channel configuration, masking, and megacontrol fields.
- `MMEA5_ADDRDEC*`: address decoder bank/misc config, harvest enable controls, per-decoder chip-select base/mask/config/select fields for decoders `0`, `1`, and `2`.
- `MMEA5_IO_*`: IO read/write client grouping, combine flush timers, burst limits, and priority/urgency/quantization controls, mirroring many GMI patterns.
- `MMEA5_SDP_*`: SDP arbitration, final burst/throttle/error controls, DRAM/GMI/IO priorities, credits, tag reserves, VC credit reserves, and request controls.
- `MMEA5_MISC`, `MMEA5_LATENCY_SAMPLING`, `MMEA5_PERFCOUNTER*`, `MMEA5_EDC_CNT*`, `MMEA5_DSM_CNTL*`: miscellaneous arbitration toggles, latency sampler filters, performance counter configuration/results, error counters, and memory diagnostic/error injection controls.

The dominant convention is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. Fields are packed into 32-bit register words using hexadecimal masks with `L` suffixes. Many repeated field layouts are visible: 2-bit client group IDs for CIDs 0-31, 3-bit per-group coefficients, 4-bit column/bank selectors, 8-bit threshold fields, and full high-bit masks such as `0x80000000L`.

Dependencies are implicit: this header depends on matching register-address definitions elsewhere and on AMDGPU helper macros or driver code that applies shifts/masks when programming registers. The chunk itself includes no includes, types, functions, or guards in the visible range.

Integration role: this is ABI/binary-tooling-relevant hardware description data. Incorrect masks or shifts would cause the driver to program wrong MMHUB register bits, affecting memory routing, arbitration, throttling, error handling, performance counters, or diagnostic injection. Tools that parse AMD register headers can use these definitions to map raw MMIO values back to named fields.

Risks and study notes:

- The chunk begins mid-definition and ends mid-`MMEA5_DSM_CNTL2`, so nearby file guard, license, register address definitions, and remaining masks are not visible.
- Repetition makes copy/paste or generation errors hard to spot manually; consistency checks should compare each mask width against its shift and expected field width.
- High-bit masks using `L` may be signed-width sensitive on unusual C targets, though Linux kernel builds target known ABI assumptions.
- Some register comments have no visible field definitions, for example `MMEA5_ADDRNORMDRAM_GLOBAL_CNTL`, `MMEA5_ADDRNORMGMI_GLOBAL_CNTL`, and `MMEA5_DSM_CNTLB`; this may indicate empty/reserved registers or definitions outside the chunk.
- Study this file as a hardware register map, not as algorithmic code: useful questions are field width, packing, read/write domain symmetry, and whether related DRAM/GMI/IO register families stay layout-compatible.

### Chunk 13: `chunk-84b21e683fc3-00013-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`

This chunk is a hardware register bitfield header for AMD MMHUB 1.7. It defines C preprocessor constants for register field shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. There is no executable logic here; the file is a source-level hardware ABI map used by driver code to compose, extract, and test MMIO register values.

Important visible register groups include:

- `MMEA5_*`: DSM/ECC/error injection, clock gating, EDC mode, error status, address decode, request blocking, and miscellaneous always-on controls.
- `MC_VM_MX_L1_TLB*_STATUS`: L1 TLB busy/parity status bits for TLB instances 0-7.
- `MC_VM_MX_L1_PERFCOUNTER*`: L1 performance counter configuration and result control.
- `PCTL0_*`: MMHUB power-control/deep-sleep controls, overrides, ignore masks, per-slice deep-sleep allowance, slice busy config, and miscellaneous lock/timer controls.
- `ATC_L2_*`: ATC L2 translation/cache control, cache data registers, status, clock gating, memory power, DSM error injection, transaction limits, and real-time class grouping.
- `L2TLB_*` and `UTC_GPUVA_VMID_TRANSLATION_ASSIST_*`: L2 TLB status and explicit translation-assist request/response fields including address, VMID/VFID, permissions, client ID, ACK/NACK, and attributes.
- `VM_L2_*`: VM L2 cache control, invalidate controls, status, dummy page fault controls, protection fault control/status/address/default-address fields, identity aperture mapping, cache parity, clock gating, ECC controls/status, and EDC configuration.
- `VM_CONTEXT0_CNTL` through partial `VM_CONTEXT10_CNTL`: repeated per-context VM control fields for enabling contexts, page-table depth/block size, retry behavior, and interrupt/default handling for range, dummy-page, PDE0, valid, read, write, and execute protection faults.

Dependencies are implicit: visible code depends only on the C preprocessor and consumers knowing the corresponding MMIO register addresses. This chunk provides masks/shifts but not register offsets, access helpers, or semantic enums. It is likely included by AMDGPU register programming code that writes fields via mask/shift helpers.

Integration role is hardware-contract critical. These constants encode bit positions in MMHUB registers, so they form part of the driver’s binary-facing interface to the GPU. Fault handling, cache invalidation, virtual memory setup, power management, performance counters, and ECC/error-injection paths all depend on these values being exact.

Risks are mainly correctness and side effects. A wrong mask or shift can silently program the wrong hardware bit. Some fields are especially sensitive: `CRASH_ON_*`, fault interrupt enables, cache invalidation, parity/ECC injection, deep-sleep overrides, critical register locks, and request blocking. The chunk starts and ends mid-file, so surrounding include guards, register offset definitions, and the completion of `VM_CONTEXT10_CNTL` are not visible.

Study notes: read these definitions as register schema, not behavior. For each field, apply `(value << SHIFT) & MASK` when constructing writes, and use `(reg & MASK) >> SHIFT` when decoding. Repeated slice/context/perfcounter blocks usually share layouts, but the exact visible constants should still be treated as authoritative per register.

### Chunk 14: `chunk-84b21e683fc3-00014-of-00014`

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
