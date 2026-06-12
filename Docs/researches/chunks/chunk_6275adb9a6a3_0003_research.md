# Chunk Research: chunk_6275adb9a6a3_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`
Line range: 4720-7079

## Scope

This chunk is a generated AMDGPU MMHUB 1.7 register shift/mask header fragment. It contains preprocessor `#define` constants only: no functions, no types, no executable statements, and no runtime storage. The constants describe bit positions and masks for DAGB2 write-side registers and a large part of the DAGB3 read/write register block.

The range starts in the tail of `DAGB2_WR_OUTPUT_DAGB_MAX_BURST`, before the `DAGB2_WR_OUTPUT_DAGB_LAZY_TIMER` comment, and ends inside `DAGB3_FATAL_ERROR_STATUS3` before all of that register's masks are visible. There are 2,182 `#define` entries in the requested range.

## APIs and Data Definitions

- Tail of `DAGB2_WR_OUTPUT_DAGB_MAX_BURST` at lines 4720-4721: only the final `VC6` and `VC7` masks are included; the shifts and earlier masks are outside this chunk.
- DAGB2 write DAGB output, clock, address, and data controls:
  - `DAGB2_WR_OUTPUT_DAGB_LAZY_TIMER` defines 4-bit lazy timer fields for `VC0` through `VC7`.
  - `DAGB2_WR_CGTT_CLK_CTRL`, `DAGB2_L1TLB_WR_CGTT_CLK_CTRL`, and `DAGB2_ATCVM_WR_CGTT_CLK_CTRL` expose clock gating delay/hysteresis fields plus soft-stall and light-sleep override bits.
  - `DAGB2_WR_ADDR_DAGB*` and `DAGB2_WR_DATA_DAGB*` expose DAGB enable, jump-ahead/self-init identity fields, and per-client `MAX_BURST`/`LAZY_TIMER` nibbles for clients 0-15.
- DAGB2 write virtual-channel and arbitration controls:
  - `DAGB2_WR_VC0_CNTL` through `DAGB2_WR_VC7_CNTL` define per-VC GMI/client level, credit, hysteresis, fair-latency, and enable bits.
  - `DAGB2_WR_CNTL_MISC`, `DAGB2_WR_TLB_CREDIT`, `DAGB2_WR_DATA_CREDIT`, `DAGB2_WR_MISC_CREDIT`, `DAGB2_WR_OSD_CREDIT_CNTL*`, and `DAGB2_WR_ATOMIC_FIFO_CREDIT_CNTL1` define arbitration, FIFO, TLB, OSD, and atomic-credit fields.
  - `DAGB2_WRCLI_*_PENDING` and snoop override registers define full-width or near-full-width busy/enable bitmaps for write-client pending state and GPU snoop behavior.
- DAGB2 diagnostic and performance registers:
  - `DAGB2_DAGB_DLY`, `DAGB2_CNTL_MISC`, and `DAGB2_CNTL_MISC2` expose delay selection, EA VC remapping, bandwidth gap/init cycles, urgency controls, clock-gating disable bits, HDP CID, and deadlock-credit tuning.
  - `DAGB2_FATAL_ERROR_*` defines fatal error filter/clear/status fields for captured CID, address, tag, VFID/VF, access space, IO/size, FED, operation, snoop, invalidation, NACK, read-only, memlog, and EOP metadata.
  - `DAGB2_FIFO_EMPTY`, `DAGB2_FIFO_FULL`, `DAGB2_WR_CREDITS_FULL`, `DAGB2_RD_CREDITS_FULL`, and `DAGB2_PERFCOUNTER*` define status bitmaps and three configurable performance counters.
  - `DAGB2_L1TLB_REG_RW` and `DAGB2_RESERVE1` through `DAGB2_RESERVE4` expose low-level register read/write and reserved fields.
- DAGB3 address block begins at line 5388 with `// addressBlock: mmhub_dagb_dagbdec3`.
  - `DAGB3_RDCLI0` through `DAGB3_RDCLI15` and `DAGB3_WRCLI0` through `DAGB3_WRCLI15` define per-client request labels and routing attributes such as client ID, VCE/UTCL2 return mapping, virtual-channel use, security, atomic behavior, and pass-through selection.
  - `DAGB3_RD_*` mirrors DAGB read-side control: read DAGB enable/jump fields, output lazy/max-burst VC nibbles, clock-gating controls, per-client address burst/timer fields, VC0-VC7 control, read TLB credit, return-credit controls, and read-client pending bitmaps.
  - `DAGB3_WR_*` mirrors the DAGB2 write-side groups for write control, GMI control, address/data DAGB control, per-client burst/timer fields, VC0-VC7 control, write credits, OSD/atomic controls, snoop override, pending bitmaps, delay, misc, and fatal error capture.

These macros are the local API exposed by this header: consumers combine each `*_SHIFT` and `*_MASK` with the corresponding register offset macro from an offset header to compose, decode, or test hardware register values.

## Control Flow

- Runtime control flow is absent. The only sequencing is the generated declaration order of register groups.
- The logical flow moves from the tail of DAGB2 write-output maximum-burst definitions into complete DAGB2 write-path controls, then diagnostics/perf/status, then into DAGB3's `mmhub_dagb_dagbdec3` block.
- Within each register group, shifts are generally emitted before masks. Consumers are expected to use the matching pair for the same register and field name.
- DAGB3 read definitions precede DAGB3 write definitions, and both use repeated structures: 16 client registers, top-level control registers, per-VC controls, credit/pending controls, and diagnostic/status registers.

## State and Invariants

- All state represented here is hardware state, not C memory state. The header only provides constants that describe register layouts.
- Common invariant patterns visible in the chunk:
  - Eight-VC nibble registers use shifts `0x0, 0x4, ... 0x1c` and masks from `0x0000000F` through `0xF0000000`.
  - Client burst/timer split registers cover clients 0-7 in suffix `0` and clients 8-15 in suffix `1`, again as 4-bit fields.
  - Clock-gating control registers use `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE`, and `LS_OVERRIDE*` bits with the same layout across DAGB2/DAGB3 and read/write/L1TLB/ATCVM variants.
  - VC control groups repeat per virtual channel and expose level/credit/hysteresis/fair-latency/enable fields with consistent masks.
  - Pending and snoop override registers use a full 32-bit `ENABLE` or `BUSY` field, implying bitmap-style interpretation by client index or internal pipeline source.
  - Fatal error status registers are multiword: status0 carries validity/CID/address-low, status1 carries address-high, status2 carries tag/VFID/access attributes, and status3 carries operation/protocol attributes.
- The `L` suffix on mask constants makes them C long integer constants. Consumers must account for the target C type width when shifting or combining these masks.

## Dependencies

- This file depends on inclusion by AMDGPU/MMHUB code that knows the matching register offsets. For this exact ASIC generation, visible paired offsets are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_offset.h`; for example `regDAGB2_WR_OUTPUT_DAGB_LAZY_TIMER` is defined there at offset `0x0142`, and `regDAGB3_FATAL_ERROR_STATUS3` at offset `0x01f0`.
- Consumers typically also depend on AMDGPU register access helpers and field-preparation macros elsewhere in the driver tree. This chunk itself does not define those helpers.
- The register names and fields are hardware-contract dependencies. Neighboring generated headers for other MMHUB/IP revisions contain similar but not identical layouts, so code must include the header matching the active ASIC version.
- The line range has no include guards or preprocessor conditionals visible; those are outside this chunk and control safe inclusion of the full header.

## Risks

- Because this is a generated hardware interface, a wrong bit mask or shift can silently corrupt hardware programming, status decoding, or diagnostics while still compiling cleanly.
- The chunk starts mid-register at `DAGB2_WR_OUTPUT_DAGB_MAX_BURST`, so a reviewer using only this report cannot validate the complete VC0-VC7 layout for that register.
- The chunk ends mid-register at `DAGB3_FATAL_ERROR_STATUS3`; `MEMLOG_MASK` and `EOP_MASK` are immediately after the requested range and are needed for the complete status3 definition.
- DAGB2 and DAGB3 names are highly repetitive. Copy/paste or generated-table drift can produce plausible but wrong references, especially between read/write, address/data, and DAGB2/DAGB3 variants.
- Full-width masks such as `0xFFFFFFFFL` can be sensitive to signedness and width if consumed outside the established kernel register helper patterns.
- Cross-generation reuse is risky: nearby `mmhub_1_8_0_sh_mask.h` changes some fatal error status3 fields, so assuming all MMHUB revisions share this exact bit layout would be unsafe.

## Unresolved Cross-Chunk References

- The beginning of `DAGB2_WR_OUTPUT_DAGB_MAX_BURST` is before line 4720.
- The remaining masks for `DAGB3_FATAL_ERROR_STATUS3` and following DAGB3 FIFO/performance-counter definitions are after line 7079.
- The include guard, file-level license/provenance, and any generated-file comments are outside this chunk.
- Register offset definitions live outside this chunk in the corresponding `mmhub_1_7_offset.h` file.
- Actual read/modify/write call sites that use these macros are outside this header and must be inspected separately to determine which fields are actively programmed by the Linux AMDGPU driver.
