# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`
Chunk count: 10

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h/chunk-b1c008bef972-00001-of-00010_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h/chunk-b1c008bef972-00002-of-00010_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h/chunk-b1c008bef972-00003-of-00010_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h/chunk-b1c008bef972-00004-of-00010_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h/chunk-b1c008bef972-00005-of-00010_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h/chunk-b1c008bef972-00006-of-00010_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h/chunk-b1c008bef972-00007-of-00010_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h/chunk-b1c008bef972-00008-of-00010_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h/chunk-b1c008bef972-00009-of-00010_research.md` |
| 10 | 2359296-2515645 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h/chunk-b1c008bef972-00010-of-00010_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-b1c008bef972-00001-of-00010`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`

Partial view of an AMDGPU MMHUB 1.8.0 register shift/mask header. This chunk defines C preprocessor constants for MMHUB DAGB register bitfields, pairing each field with `__SHIFT` and `__MASK` macros. There are no functions, structs, enums, or runtime logic here; its role is ABI/hardware-facing register description for driver code that programs or decodes ASIC registers.

Important symbol families visible:

- Include guard: `_mmhub_1_8_0_SH_MASK_HEADER`.
- Address blocks:
  - `aid_mmhub_dagb_dagbdec0`
  - `aid_mmhub_dagb_dagbdec1`
- Repeated client controls:
  - `DAGB0_RDCLI0..15`
  - `DAGB0_WRCLI0..15`
  - `DAGB1_RDCLI0..15` begins in this chunk.
- Common client fields include `VIRT_CHAN`, `CHECK_TLB_CREDIT`, `URG_HIGH`, `URG_LOW`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`.
- Read/write control and credit registers include `*_RD_CNTL`, `*_WR_CNTL`, `*_GMI_CNTL`, `*_VCn_CNTL`, `*_CNTL_MISC`, `*_TLB_CREDIT`, `*_RDRET_CREDIT_CNTL`, `*_WR_DATA_CREDIT`, `*_WR_MISC_CREDIT`, and OSD/atomic FIFO credit controls.
- Clock-gating controls use repeated fields such as `ON_DELAY`, `OFF_HYSTERESIS`, `LS_ASSERT_HYSTERESIS`, `LS_OVERRIDE`, and `SOFT_OVERRIDE`.
- Status/debug/perf-related definitions include pending masks, FIFO empty/full masks, fatal error status fields, and performance counter config/result fields.

Dependencies are minimal and macro-only. Consumers are expected to include this alongside corresponding register offset headers and use these masks/shifts with register read-modify-write helpers. The `L` suffix on masks makes these long integer constants, matching common AMD register-header style.

Integration role: this header is a generated-style hardware contract between MMHUB 1.8.0 register layout and DRM AMDGPU implementation code. It enables symbolic manipulation of packed 32-bit register fields, especially bandwidth arbitration, virtual channel mapping, credits, TLB behavior, clock gating, fatal-error capture, and performance counters.

Risks and cautions:

- Field values are hardware ABI: changing any mask or shift can silently misprogram the GPU.
- The file is highly repetitive; copy/paste or generator defects can be hard to spot manually.
- Many masks cover high bits, including `0x80000000L`; consumers should avoid signed overflow assumptions and use suitable unsigned register types.
- This chunk is incomplete and ends during `DAGB1_RD_VC4_CNTL`, so later DAGB1 definitions and the final `#endif` are not visible here.
- No semantic validation exists in this header; correctness depends on generated register specs and consuming code using masks/shifts consistently.

Study notes: read this as data, not behavior. The naming pattern is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. To encode a field, shift the value by `__SHIFT` and mask with `__MASK`; to decode, mask first and shift down. The visible DAGB0 read and write sections are structurally similar, while DAGB1 repeats the read-side layout shown so far.

### Chunk 2: `chunk-b1c008bef972-00002-of-00010`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`

This chunk is a generated-style AMDGPU MMHUB register bitfield header. It defines `*_SHIFT` and `*_MASK` constants for MMHUB 1.8.0 DAGB register fields, covering the tail of `DAGB1` and the beginning of `DAGB2`. These macros are intended for register packing/unpacking in low-level driver code, not for standalone logic.

Important symbol groups visible:

- `DAGB1_RD_VC[4-7]_CNTL`, `DAGB1_WR_VC[0-7]_CNTL`, and `DAGB2_RD_VC[0-7]_CNTL`: virtual-channel credit and bandwidth controls. Common fields include `STOR_CREDIT`, `EA_CREDIT`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`.
- `DAGB1_RDCLI*`, `DAGB1_WRCLI*`, `DAGB2_RDCLI*`, `DAGB2_WRCLI*`: per-client read/write control fields for 16 clients, with virtual-channel selection, TLB credit checking, urgency thresholds, bandwidth limits, and OSD limits.
- `*_CNTL`, `*_GMI_CNTL`, `*_CNTL_MISC`, `*_CNTL_MISC2`: global DAGB read/write control and miscellaneous configuration, including clock/window settings, IO level override, VC sharing, credit pool sizing, remap fields, clock-gating disables, and urgency behavior.
- `*_ADDR_DAGB*`, `*_DATA_DAGB*`, `*_OUTPUT_DAGB*`: DAGB arbitration/burst/lazy-timer configuration for address, data, and output paths, generally packed as 4-bit fields for VC or client slots.
- `*_CGTT_CLK_CTRL`, `*_L1TLB_*_CGTT_CLK_CTRL`, `*_ATCVM_*_CGTT_CLK_CTRL`: clock-gating timing and override controls with `ON_DELAY`, `OFF_HYSTERESIS`, `LS_ASSERT_HYSTERESIS`, `LS_OVERRIDE`, and `SOFT_OVERRIDE`.
- Error/status/perf groups for `DAGB1`: `DAGB1_FATAL_ERROR_*`, `DAGB1_FIFO_EMPTY`, `DAGB1_FIFO_FULL`, `DAGB1_WR_CREDITS_FULL`, `DAGB1_RD_CREDITS_FULL`, `DAGB1_PERFCOUNTER*`, and `DAGB1_L1TLB_REG_RW`.

Dependencies are implicit: this header provides constants consumed by AMDGPU MMHUB initialization, diagnostics, perf counter, and register access code elsewhere. It depends on matching register address definitions from neighboring AMD ASIC register headers; this chunk only supplies bit positions and masks, not register offsets or helper functions.

Integration role: code using these macros will typically combine a value with `FIELD << *_SHIFT` and `*_MASK`, often via AMDGPU register-field helper macros. Correctness depends on these constants matching the hardware register spec exactly. The repeated `DAGB1`/`DAGB2` and read/write symmetry suggests this file is machine-generated from ASIC register descriptions.

Risks and maintenance notes:

- Manual edits are high risk: a one-bit shift or mask error can silently misprogram MMHUB arbitration, credit accounting, clock gating, or fatal-error decoding.
- Many register layouts are repeated across clients/VCs/DAGB instances; duplication makes visual review difficult and favors generator-based validation.
- Several masks cover high bits, e.g. `0x80000000L`, `0xFC000000L`, `0xFFFFFFFFL`; callers should use unsigned-width-safe register types to avoid signedness surprises.
- The chunk starts and ends mid-file, so include guards, includes, earlier `DAGB1` definitions, complete `DAGB2` coverage, and any trailing metadata are not visible here.

Study notes: read the macro name from left to right as `BLOCK_REGISTER__FIELD_{SHIFT|MASK}`. For example, `DAGB1_FATAL_ERROR_STATUS3__OP_MASK` extracts the `OP` field from `DAGB1_FATAL_ERROR_STATUS3`, while `DAGB2_WRCLI10__MAX_BW_MASK` targets the max-bandwidth field for DAGB2 write client 10. The repeated layouts make it useful to compare corresponding `RD`/`WR` and `DAGB1`/`DAGB2` groups when studying MMHUB arbitration behavior.

### Chunk 3: `chunk-b1c008bef972-00003-of-00010`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`

Partial chunk of an AMD GPU MMHUB ASIC register shift/mask header. It defines C preprocessor constants for bitfield positions and masks, not executable logic. The visible region covers DAGB register blocks, mainly `DAGB2`, complete-looking `DAGB3`, and the start of `DAGB4`.

Purpose: provide ABI/hardware-facing register field metadata for MMIO programming. Each symbol follows the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, allowing driver code to construct, extract, or update packed 32-bit register values.

Important visible register groups:
- `DAGB2_WR_*`: write-side DAGB2 controls for data/address burst sizing, lazy timers, virtual-channel credits, TLB/data/misc credits, snoop overrides, pending/busy state, delay, fatal error status, FIFO/credit fullness, performance counters, and L1 TLB register read/write controls.
- `DAGB3_RDCLI0..15` and `DAGB3_WRCLI0..15`: repeated per-client read/write controls with fields such as `VIRT_CHAN`, `CHECK_TLB_CREDIT`, urgency thresholds, max/min bandwidth, OSD limiter, and max outstanding depth.
- `DAGB3_RD_*` / `DAGB3_WR_*`: shared read/write control, GMI control, DAGB enable/jump/self-init/identity fields, output burst/lazy-timer fields, clock-gating controls, per-client max burst/lazy timers, VC credit controls, pending/busy status, fatal error capture, FIFO status, performance counters, and L1 TLB access controls.
- `DAGB4_RDCLI0..`: begins the next replicated address block, but the chunk ends mid-definition at `DAGB4_RDCLI2__VIRT_CHAN_MASK`.

Configuration style:
- Most per-client fields are nibble-packed: clients or VCs occupy 4-bit lanes at shifts `0x0`, `0x4`, `0x8`, etc., with masks like `0x0000000F`, `0x000000F0`, through `0xF0000000`.
- Credit fields use wider packed lanes, commonly 5-bit, 6-bit, 7-bit, or 8-bit fields.
- Status/pending registers often expose full-width `BUSY_MASK 0xFFFFFFFFL`.
- Fatal error status splits address and request metadata across `STATUS0..3`, including `VALID`, `CID`, address low/high, `TAG`, `VFID`, `VF`, `SPACE`, `IO`, `SIZE`, `SNOOP`, `NACK`, and related flags.

Dependencies and integration role: this header has no visible includes or functions in the chunk. Its dependency surface is macro consumers in AMD DRM/MMHUB code that need exact register field encodings. It is ABI/binary-tooling relevant because incorrect masks or shifts directly change hardware register programming and status decoding.

Risks:
- The chunk starts and ends inside definitions, so the first and last lines are incomplete partial views.
- These constants are highly repetitive; copy/paste or generation errors would be hard to spot manually.
- `L`-suffixed masks like `0xFFFFFFFFL` depend on C integer typing; consumers should avoid unintended signedness or truncation assumptions.
- Reserved masks such as `DAGB*_L1TLB_REG_RW__RESERVE_MASK` should not be casually written unless hardware documentation requires it.

Study notes:
- Treat this file as generated hardware metadata, not policy logic.
- Compare `DAGB2` and `DAGB3` patterns when validating consistency; many fields are structurally identical with only the block prefix changed.
- For debugging, the fatal-error and pending/busy groups are the most useful visible symbols; for performance tuning, focus on CLI bandwidth, VC credit, OSD credit, burst, lazy timer, and perfcounter config fields.

### Chunk 4: `chunk-b1c008bef972-00004-of-00010`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`

This chunk is a generated-style AMDGPU MMHUB register bitfield header. It defines `_SHIFT` and `_MASK` constants for hardware registers in the `mmhub_1_8_0` ASIC register space. There are no functions or data structures visible, only C preprocessor macros encoding register layouts.

Purpose:
- Provides bit positions and masks for MMHUB/DAGB/MMEA register fields.
- Enables driver code to compose, extract, or update 32-bit register values without hard-coded literals.
- Represents a hardware/software ABI surface: changing masks or shifts would change how the driver programs the GPU MM hub.

Important symbols and configuration:
- `DAGB4_RDCLI*` and `DAGB4_WRCLI*`: repeated read/write client controls for clients `0..15`, with fields such as `VIRT_CHAN`, `CHECK_TLB_CREDIT`, `URG_HIGH`, `URG_LOW`, `MAX_BW`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`.
- `DAGB4_RD_CNTL` / `DAGB4_WR_CNTL`: global read/write DAGB controls for clock frequency, bandwidth windows, IO level override, shared VC count, and jump behavior.
- `DAGB4_*_GMI_CNTL`, `*_ADDR_DAGB`, `*_OUTPUT_DAGB_*`, `*_VC*_CNTL`, `*_CNTL_MISC`, `*_TLB_CREDIT`: bandwidth, credit, burst, lazy timer, virtual-channel, and TLB-related configuration.
- `DAGB4_*_CGTT_CLK_CTRL`: clock-gating timing and override fields for DAGB, L1TLB, and ATCVM read/write paths.
- `DAGB4_*_PENDING`, `FIFO_EMPTY`, `FIFO_FULL`, `*_CREDITS_FULL`: status-style registers with broad `BUSY`, `EMPTY`, or `FULL` masks.
- `DAGB4_FATAL_ERROR_*`: fatal error control, clear, and multiword status fields for validity, client ID, address fragments, VF/VFID, operation, security level, snoop, NACK, and related transaction metadata.
- `DAGB4_PERFCOUNTER*`: performance counter low/high words and counter configuration fields.
- `DAGB4_L1TLB_REG_RW`: L1 TLB register read/write control and validation-related fields.
- `MMEA0_*`: beginning of `aid_mmhub_ea_mmeadec0` address block definitions for DRAM/GMI read/write client-to-group maps, group-to-VC maps, lazy timers, CAM controls, page burst limits, and priority policy registers.

Dependencies:
- The chunk itself has no visible includes or type dependencies.
- It is likely consumed with companion register-address headers and common AMDGPU register helper macros that apply `MASK`/`SHIFT` pairs.
- All symbols assume 32-bit register values; masks use `L` suffixed integer constants.

Integration role:
- This file is a low-level register contract for the AMDGPU DRM driver.
- Higher-level MMHUB initialization, memory management, power/clock gating, performance counter, and error handling code can use these macros to program hardware fields consistently.
- The `DAGB4` and `MMEA0` naming groups indicate separate hardware blocks or address blocks within the MMHUB register map.

Risks:
- The file is highly repetitive; copy/paste or generation errors in a single mask/shift pair would silently corrupt hardware programming.
- Many read/write variants mirror each other. A subtle mismatch between `RD` and `WR` fields should be treated as intentional only if confirmed against hardware specs.
- Several masks cover high bits such as `0xFC000000L`, `0xFE000000L`, or full-width `0xFFFFFFFFL`; signedness assumptions in consuming code could matter if values are not handled as unsigned.
- Because this is hardware ABI data, manual edits are risky unless derived from the authoritative register database.
- The chunk starts and ends mid-file, so header guards, includes, previous register definitions, and later `MMEA0_GMI_WR...` definitions are not visible.

Study notes:
- Macro naming follows `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Common field widths are easy to infer from masks: virtual channels often use 3 bits, client group maps use 2 bits per CID, VC controls often use 4-8 bit credit/bandwidth fields.
- `DAGB4_RD*` and `DAGB4_WR*` are good pattern anchors for understanding how AMDGPU models symmetric read/write hardware paths.
- `MMEA0_*_CLI2GRP_MAP*` maps 32 client IDs into four groups, while `*_GRP2VC_MAP` maps those groups onto virtual channels.

### Chunk 5: `chunk-b1c008bef972-00005-of-00010`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`

Partial view of an AMD GPU MMHUB 1.8.0 register shift/mask header. The visible chunk is entirely C preprocessor definitions for register bitfields, not executable code: each register field has a `__SHIFT` and/or `_MASK` macro using 32-bit hex constants with `L` suffix.

Important visible register families:

- `MMEA0_*`: completes a large block for MMEA0 GMI/IO arbitration, priority, urgency, SDP, perf counter, error, DSM, clock, and EDC controls.
- `MMEA1_*`: starts `addressBlock: aid_mmhub_ea_mmeadec1`, mirroring many MMEA0-style definitions for DRAM/GMI/IO client-to-group maps, group-to-VC maps, lazy request accumulation, CAM controls, page burst limits, and priority policy.
- Repeated patterns:
  - `*_CLI2GRP_MAP0/1`: maps client IDs `CID0..CID31` into 2-bit groups.
  - `*_GRP2VC_MAP`: maps four groups to 3-bit virtual channels.
  - `*_PRI_AGE`, `*_PRI_QUEUING`, `*_PRI_FIXED`, `*_PRI_URGENCY`: priority arbitration coefficients and modes.
  - `*_PRI_URGENCY_MASKING`: one mask bit per `CID0..CID31`.
  - `*_PRI_QUANT_PRI1/2/3`: four 8-bit thresholds per register.
  - `MMEA0_SDP_*`: SDP arbitration, burst limits, read-only VC flags, credits, tag reserves, request controls.
  - `MMEA0_*_ERR_STATUS_*`: corrected/uncorrected error status layouts with address, memory ID, ECC/parity/info/count fields.
  - `MMEA0_DSM_*`: memory diagnostic/single-write/error-injection controls.
  - `MMEA0_CGTT_CLK_CTRL`, `MMEA0_EDC_MODE`, `MMEA0_MISC*`: clock gating, error-detection, throttling, request blocking, and miscellaneous arbitration policy fields.

Dependencies are purely preprocessor-level in the visible chunk. There are no includes, structs, enums, inline helpers, or functions here. Consumers must supply register access code and use these constants to pack/unpack hardware register values.

Integration role: this file is ABI/binary-tooling relevant because the constants encode hardware register layouts. Driver code writing MMHUB registers must use matching shifts and masks to avoid touching adjacent fields. The repeated MMEA0/MMEA1 layouts suggest multiple MMHUB EA decoder instances with parallel register schemas.

Risks:

- Manual edits are high risk: a wrong mask or shift silently programs the wrong hardware bits.
- Many fields are patterned but not identical; copy/paste validation should compare names, bit widths, and offsets.
- Full-width masks such as `0x80000000L`, `0xFFFFFFFFL`, and high-nibble fields rely on correct integer width/sign behavior in consumers.
- This chunk begins and ends mid-file, so header guards, includes, earlier MMEA0 definitions, and later MMEA1 IO definitions are not visible.

Study notes:

- Treat this as generated hardware-description data.
- Learn the naming convention: `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`.
- For field updates, expected usage is mask-clear plus shifted value insertion.
- Useful audit targets are consistency between MMEA0 and MMEA1 mirrored blocks, and between `_SHIFT` offsets and `_MASK` bit ranges.

### Chunk 6: `chunk-b1c008bef972-00006-of-00010`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`

This chunk is a generated-style AMD GPU MMHUB 1.8.0 register bitfield header. It defines C preprocessor constants for register field shifts and masks, mostly for `MMEA1` and `MMEA2` memory-management/eA decoder blocks. There is no executable logic here; its purpose is to let driver code construct, update, and decode 32-bit MMIO register values without hard-coded bit positions.

Important symbols are the repeated `__SHIFT` and `_MASK` pairs. Visible groups include client-to-group maps such as `MMEA1_IO_WR_CLI2GRP_MAP0/1` and many `MMEA2_*_CLI2GRP_MAP0/1` registers, where 32 client IDs are packed as 2-bit group selectors. Priority and arbitration controls include `*_PRI_AGE`, `*_PRI_QUEUING`, `*_PRI_FIXED`, `*_PRI_URGENCY`, `*_PRI_QUANT_PRI{1,2,3}`, plus burst/combining controls like `*_COMBINE_FLUSH`, `*_GROUP_BURST`, `*_PAGE_BURST`, `*_CAM_CNTL`, and `*_LAZY`.

The `MMEA1_SDP_*` definitions describe SDP arbitration, priority, credits, tag reservation, virtual-channel credit reservation, request control, and misc behavior. Error and reliability-related fields appear in `MMEA1_UE_ERR_STATUS_*`, `MMEA1_CE_ERR_STATUS_*`, `MMEA1_EDC_MODE`, `MMEA1_ERR_STATUS`, and `MMEA1_DSM_CNTL*`, including ECC/parity status, fatal/uncorrectable/correctable counters, poison/FED flags, and error-injection or DSM irritator controls. `MMEA1_PERFCOUNTER_*` and `MMEA1_LATENCY_SAMPLING` expose performance counter and latency sampler configuration fields.

Dependencies are implicit: this header is meant to be paired with address/register offset definitions elsewhere and consumed by AMD DRM kernel code that performs MMIO reads/writes. It depends only on the C preprocessor and fixed-width register conventions; all masks are 32-bit-style hex constants with `L` suffixes.

Integration role is ABI/hardware-facing: these constants encode the contract between the driver and ASIC register layout. Any consumer likely combines values as `(value << FIELD__SHIFT) & FIELD_MASK`, or uses AMD register helper macros that expect this naming convention. Because the file is hardware register metadata, correctness matters more than style.

Risks: the chunk starts mid-definition and ends truncated at `#define MMEA2_IO_WR_PRI_URGENCY_MASKING__`, so this is not independently compileable as shown. Manual edits would be high risk: a single bad mask or shift silently writes the wrong hardware field. Many blocks are mechanically repetitive across DRAM/GMI/IO, read/write, and MMEA1/MMEA2; copy-paste errors would be difficult to spot by inspection. Some masks use the sign bit, e.g. `0x80000000L`; downstream code should avoid signed arithmetic assumptions.

Study notes: recognize the recurring packing patterns. `CLI2GRP_MAP0/1` uses sixteen 2-bit fields per register. Priority coefficient registers use 3-bit fields per group. Threshold/burst registers often pack four 8-bit fields. Urgency masking registers use one bit per CID across 32 clients. `MMEA2` appears to restart a parallel register namespace after the comment `addressBlock: aid_mmhub_ea_mmeadec2`, mirroring many `MMEA1` concepts for another decoder block.

### Chunk 7: `chunk-b1c008bef972-00007-of-00010`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield header for MMHUB 1.8.0. It defines `#define` constants for register field shifts and masks, with names encoding block, register, field, and whether the constant is a `__SHIFT` or `_MASK`. The visible slice starts mid-definition for `MMEA2_IO_WR_PRI_URGENCY_MASKING` and then covers the end of the `MMEA2` register fields plus a large portion of the `MMEA3` address block (`aid_mmhub_ea_mmeadec3`).

Important visible symbol groups include:

- `MMEA2_*` and `MMEA3_*`: per-MMEA register field definitions.
- Client-to-group maps: `*_CLI2GRP_MAP0/1`, mapping CID0-CID31 into 2-bit groups.
- Group-to-VC maps: `*_GRP2VC_MAP`, mapping groups 0-3 to 3-bit virtual channels.
- Arbitration and priority controls: `*_PRI_AGE`, `*_PRI_QUEUING`, `*_PRI_FIXED`, `*_PRI_URGENCY`, `*_PRI_QUANT_PRI{1,2,3}`.
- Urgency masks: `*_PRI_URGENCY_MASKING`, one bit per CID0-CID31.
- SDP controls: `*_SDP_ARB_DRAM`, `*_SDP_ARB_GMI`, `*_SDP_ARB_FINAL`, `*_SDP_*_PRIORITY`, credits, tag reserves, VC credit reserves, and request controls.
- Error/EDC controls in the `MMEA2` part: `MMEA2_UE_ERR_STATUS_*`, `MMEA2_CE_ERR_STATUS_*`, `MMEA2_ERR_STATUS`, `MMEA2_EDC_MODE`, and DSM/error-injection controls.
- Clock/power-related control: `MMEA2_CGTT_CLK_CTRL`.

Dependencies are implicit rather than expressed in this chunk: consumers are C code that includes this header and combines these masks/shifts with MMIO register read/write helpers. The header itself contains no functions, types, includes, or conditional compilation in the visible range.

Integration role: this file provides the ABI-level register layout contract between AMDGPU driver code and MMHUB hardware. Driver code should use these constants to set or extract individual fields without hard-coding bit positions. The repeated `MMEA2`/`MMEA3` structure suggests parallel hardware instances with nearly identical register layouts.

Risks and cautions:

- This is hardware-definition data; changing a mask or shift can silently corrupt MMIO programming.
- Many masks use high bits such as `0x80000000L`; signedness of `long` and integer promotion should be considered in consumers.
- The chunk begins and ends mid-file, so file guards, includes, generation comments, and remaining `MMEA3_LATENCY_SAMPLING` fields are not visible.
- Repetitive register blocks make copy/paste errors hard to detect by inspection; changes should be checked against vendor register specs or generated sources.

Study notes: recognize the naming convention first: `REGISTER__FIELD__SHIFT` gives the bit offset, while `REGISTER__FIELD_MASK` gives the aligned field mask. CID maps use 2-bit fields, group priority fields often use 3-bit or 4-bit fields, threshold registers often pack four 8-bit values, and VC credit reserves pack multiple 6-bit values.

### Chunk 8: `chunk-b1c008bef972-00008-of-00010`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`

This chunk is a partial view of an AMDGPU MMHUB 1.8.0 register bitfield mask header. It contains C preprocessor `#define`s for register field shifts and masks, mainly for `MMEA3` tail fields and a large `MMEA4` address block (`aid_mmhub_ea_mmeadec4`). No functions, structs, includes, or include guards are visible in this slice.

Important symbols are register-field macro pairs following the convention `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible `MMEA3` portion covers latency sampling, performance counters, uncorrectable/correctable error status, DSM/error injection controls, clock gating, EDC mode, general error status, and miscellaneous arbitration/throttling bits. The `MMEA4` portion repeats a broader register map for DRAM, GMI, and IO paths: client-to-group maps for CIDs 0-31, group-to-VC maps, lazy accumulation controls, CAM depth/reorder controls, page/group burst limits, priority aging/queuing/fixed/urgency controls, urgency masking, SDP arbitration, credits, VC reserves, request controls, latency sampling, perf counters, ECC/parity error status, DSM controls, and clock/error controls.

Dependencies are purely preprocessor-level: consumers need the exact macro names and constants to compose MMIO register values. The header likely pairs with address-offset definitions elsewhere, but that file is not visible here. All masks are 32-bit-style hexadecimal constants with an `L` suffix, and shifts are hexadecimal bit positions.

Its integration role is hardware ABI/binary-tooling relevant: these constants encode the exact bit layout expected by MMHUB hardware. Driver code can use them for read-modify-write sequences, performance counter programming, arbitration tuning, error handling, ECC/EDC configuration, throttling, and diagnostic/error injection paths.

Risks are mostly correctness and maintainability risks. A single wrong mask or shift silently programs the wrong hardware bit. The heavy repetition across DRAM/GMI/IO and `MMEA3`/`MMEA4` makes copy-paste drift plausible. Error-injection and DSM fields are especially sensitive because accidental enablement could affect reliability testing behavior. The chunk begins mid-definition and ends truncated at `MMEA4_MISC2__CSGRP_BURST_LIMIT_DATA_GMI...`, so this view cannot confirm surrounding guards, full register coverage, or whether all field pairs are complete.

Study notes: read each register as a packed 32-bit word. Use `*_SHIFT` to position raw field values and `*_MASK` to isolate or clear fields. Client group maps use repeated 2-bit fields for CIDs; priority/VC controls commonly use 3- or 4-bit group fields; full CID urgency masks use one bit per CID. The `MMEA4` block mirrors many policies across DRAM, GMI, and IO, so comparing same-named register families is useful for understanding the MMHUB arbitration model.

### Chunk 9: `chunk-b1c008bef972-00009-of-00010`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`

This chunk is a generated-style register field definition header for AMD MMHUB 1.8.0. It provides `__SHIFT` and `__MASK` macros for programming bitfields in MMHUB-related registers, not executable logic. The visible regions cover memory error reporting (`MMEA4_*`), power/deep-sleep control (`PCTL0_*`), L1 TLB status/perf counters (`MC_VM_MX_L1_*`), UTCL2/ATC L2 translation cache control (`ATC_L2_*`), VM L2 cache/fault handling (`VM_L2_*`), ECC/parity injection/status (`*_ECC_*`, `*_PARITY_*`), per-context VM setup (`VM_CONTEXT0_CNTL` through `VM_CONTEXT15_CNTL`), and invalidate engines (`VM_INVALIDATE_ENG*`).

Important symbols are organized by hardware address block comments such as `aid_mmhub_pctldec0`, `aid_mmhub_l1tlb_vml1dec`, `aid_mmhub_utcl2_atcl2dec`, `aid_mmhub_utcl2_vml2pfdec`, and `aid_mmhub_utcl2_vml2vcdec`. Key configuration families visible here include `PCTL0_CTRL` and related `DEEPSLEEP_*` / `PG_IGNORE_DEEPSLEEP*` registers for slice and MMHUB power gating; `MC_VM_MX_L1_PERFCOUNTER*` and result-control registers for L1 TLB performance measurement; `ATC_L2_CNTL*` for ATC L2 request depth, cache invalidation mode, fragment sizing, and clock/power gating; `VM_L2_CNTL*` for enabling L2 translation caches, fragment processing, queue sizing, invalidation, parity/ECC, and protection-fault policy; and `VM_CONTEXTn_CNTL` macros that repeat a standard page-table/protection-fault policy layout for multiple VMIDs/contexts. Dependencies are purely compile-time: code elsewhere must include this header together with matching register address headers and use the masks/shifts when assembling MMIO register values.

Integration role is low-level ABI support between the amdgpu driver and MMHUB hardware. These constants encode the hardware contract exactly, so driver init, VM setup, cache invalidation, fault handling, RAS/ECC diagnostics, and power-management code depend on them being numerically correct. The repeated patterns across slices, contexts, and invalidate engines indicate that higher-level code likely loops over instances and applies the same programming model with different base addresses.

Risks are mostly maintenance and misuse risks rather than algorithmic ones. Because this file is macro-heavy and repetitive, copy/paste or generation mistakes are hard to spot in review but can silently program the wrong bits. Some fields are safety-critical: protection-fault enables, retry/crash bits, ECC injection controls, and invalidate requests can materially change error behavior. The chunk shows many near-identical definitions, so accidental mixing of `SHIFT` vs `MASK`, wrong register family, or wrong context/slice index is a realistic integration hazard. Study notes: read it as a hardware map, not business logic; group macros by address block; track repeated templates (`VM_CONTEXTn_CNTL`, `VM_INVALIDATE_ENGn_*`, `PCTL0_SLICEn_*`) to understand the per-instance programming model; and treat comments like `// addressBlock: ...` as the main structural guide for navigating the header.

### Chunk 10: `chunk-b1c008bef972-00010-of-00010`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`

This chunk is a generated-style AMD GPU MMHUB register bitfield header. It defines `_SHIFT` and `_MASK` macros for packed hardware registers in the MMHUB 1.8.0 block, especially VM invalidation engines, VM context page-table registers, memory-controller VM apertures, virtualization, ATS/IOMMU, performance counters, L2 TLB assist paths, and CANE error/status reporting.

Important symbol groups:

- `VM_INVALIDATE_ENG5_REQ` through `VM_INVALIDATE_ENG17_REQ`: per-engine invalidate request fields. Each exposes per-VMID invalidate bits, flush type, L2 PTE/PDE invalidation bits, L1 PTE invalidation, protection-fault-status clearing, and logging.
- `VM_INVALIDATE_ENG0_ACK` through `VM_INVALIDATE_ENG17_ACK`: acknowledgement fields with `PER_VMID_INVALIDATE_ACK` and `SEMAPHORE`.
- `VM_INVALIDATE_ENG*_ADDR_RANGE_LO32/HI32`: invalidate address-range selectors, with low 31 logical-page bits plus high 5 bits.
- `VM_CONTEXT0..15_PAGE_TABLE_BASE_ADDR_*`, `START_ADDR_*`, `END_ADDR_*`: VM context page table base/start/end bit layouts, split across LO32/HI32 registers.
- `MC_VM_*`: memory-controller VM aperture, framebuffer, AGP, DRAM, HBM, XGMI, MMIO, host-mapping, and system-aperture controls.
- `MC_VM_FB_SIZE_OFFSET_VF0..15`, `VM_PCIE_ATS_CNTL_VF_0..15`, `MC_VM_XGMI_GPUIOV_ENABLE`: SR-IOV/virtual-function relevant fields.
- `VM_IOMMU_*`, `VM_PCIE_ATS_CNTL`: IOMMU enable, ATS control, STU, ATC enable.
- `ATC_L2_*`, `MC_VM_L2_*`, `L2TLB_*`: performance counter configuration/result fields and TLB status/translation assist request/response fields.
- `MM_CANE_*`: clock-gating override, error status, correctable/uncorrectable error status, ECC/parity/poison counters and metadata.

Dependencies are implicit C preprocessor usage only. This file defines constants but no functions, types, includes, or executable logic in the visible chunk. Consumers are expected to combine these masks/shifts with MMIO register read/write helpers elsewhere.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. Driver code can use these macros to construct exact register values, extract fields from MMIO reads, and avoid hard-coded bit positions. The repeated per-engine/per-VMID/per-counter definitions suggest it backs generic loops or version-specific register programming for AMDGPU MMHUB 1.8.0.

Risks:

- Bitfield constants must exactly match hardware documentation; a one-bit error can invalidate wrong VMIDs, corrupt page-table programming, or mis-handle virtualization/ATS state.
- Many groups are mechanically repeated. Copy/paste or generation mistakes are hard to spot by inspection.
- Masks use `L` suffix and full-width values like `0xFFFFFFFFL`; callers should use unsigned-width-safe operations when shifting/composing values.
- This is only a chunk. Earlier register definitions, include guards, and register address macros are not visible except the final `#endif`.

Study notes:

- Read request/ack/address-range macros together: invalidate request bits initiate work, ack bits report completion, and address-range registers bound targeted invalidations.
- VM context registers are split into low/high words; high masks are narrow for logical page-number ranges, while page-table base high masks are full 32-bit.
- Virtualization support is prominent: VF framebuffer windows, active function ID, PF/VF reset, XGMI GPUIOV enable, and per-VF ATS controls.
- Performance counter blocks follow a common pattern: `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, `CLEAR`, plus shared result-control fields for selection, triggers, clear-all, and saturation behavior.
