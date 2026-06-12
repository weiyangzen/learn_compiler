# Chunk Research: chunk_241a67dd82fa_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`
Line range: 21218-23554

## Scope

This chunk is a generated C preprocessor register-field header fragment for AMD MMHUB 1.7. It contains only `#define` constants for field shifts and masks; there are no functions, types, executable statements, branches, includes, or inline helpers in this line range.

The fragment defines 2,184 macros: 1,095 `__SHIFT` constants and 1,089 `_MASK` constants. All definitions belong to `MMEA3_` or `MMEA4_` register namespaces:

- `MMEA3_`: 1,228 macros, completing a large part of the `mmhub_ea_mmeadec3` register block.
- `MMEA4_`: 956 macros, beginning the `mmhub_ea_mmeadec4` register block at line 22533.

## API Surface

The API exposed by this chunk is the macro naming convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask for the field.

Downstream C code typically combines these constants with register read/write helpers and field-prep idioms. This chunk does not define the register addresses themselves; it only provides field metadata for registers whose address macros are expected in a companion offset/header file.

Major `MMEA3_` register groups visible here:

- `MMEA3_ADDRDEC2_*`: secondary chip-select base addresses, address masks, address configuration, bank/row/column selectors, row-map selectors, and address-normalization controls.
- `MMEA3_IO_*`: IO read/write client-to-group maps, group burst limits, combine/flush timers, aging/fixed/queue/urgency priority coefficients, urgency masking, and quantum priority thresholds.
- `MMEA3_SDP_*`: SDP arbitration for DRAM/GMI/final output, per-target priorities, tag/response credits, VC tag and credit reservations, and request-control override/blocking fields.
- `MMEA3_MISC*`, `MMEA3_MISC_AON`, `MMEA3_CGTT_CLK_CTRL`: global arbitration behavior, early write-return enables, link-manager timing, request blocking, clock-gating/test controls, and always-on link-manager behavior.
- `MMEA3_LATENCY_SAMPLING`, `MMEA3_PERFCOUNTER*`: sampler source/type/VC fields and performance counter configuration/result-control fields.
- `MMEA3_EDC_*`, `MMEA3_DSM_*`, `MMEA3_ERR_STATUS`: EDC counters/mode, DSM/error-injection controls, and error status/interrupt/busy bits.

Major `MMEA4_` register groups visible here:

- `MMEA4_DRAM_*`: DRAM read/write client-to-group maps, group-to-VC maps, lazy accumulation controls, CAM depth/reorder controls, page-burst limits, and priority coefficients/thresholds.
- `MMEA4_GMI_*`: GMI equivalents of the DRAM arbitration/control families, including page-based chaining bits in GMI CAM controls and urgency masking for CIDs 0-31.
- `MMEA4_ADDRNORM_*`: address-normalization base/limit/offset and megabase/megalimit fields for ranges 0 through part of 1.

## Control Flow

There is no runtime control flow in this chunk. The effective "flow" is structural and generated:

1. The chunk resumes inside an `MMEA3_ADDRDEC2_BASE_ADDR_SECCS*` family, starting at `SECCS2`.
2. It continues through `MMEA3_ADDRDEC2`, IO arbitration/priority, SDP arbitration, performance, EDC/DSM, error, and miscellaneous controls.
3. At line 22533, the comment `// addressBlock: mmhub_ea_mmeadec4` begins the `MMEA4_` address block.
4. `MMEA4_` definitions mirror many `MMEA3_` arbitration patterns for DRAM and GMI paths, then enter address-normalization range definitions.
5. The chunk ends inside the `MMEA4_ADDRNORM_MEGABASE_ADDR1` definition family.

Any runtime behavior is imposed by code that includes this header and writes hardware registers using these macros.

## State Model

The macros describe hardware register state, not software-owned state. The visible state categories include:

- Address decode and normalization state: chip-select enable/base bits, address masks, bank/row/column bit selectors, interleave parameters, destination fabric IDs, base/limit addresses, and high-address offsets.
- Request classification state: client ID to arbitration group maps for DRAM/GMI/IO read and write paths; group to VC maps for DRAM/GMI.
- Arbitration and QoS state: burst limits, lazy request accumulation thresholds/timeouts, CAM depths, reorder limits, fixed/aging/queuing/urgency coefficients, urgency modes, urgency masks, and quantum thresholds.
- SDP transaction state: priorities across DRAM/GMI/IO, tag limits, read/write response credits, VC reserves, request pass/chain/block-level overrides, read-only VC flags, and error-trigger controls.
- Reliability/debug state: EDC counters, EDC mode, DSM irritator data, error injection enables/delays, error status, fatal interrupt controls, and clock/test overrides.
- Observability state: latency sampler selectors and performance counter selection, trigger, enable, clear, saturation, and compare fields.

Most field layouts use compact repeated packing: 2-bit CID group entries, 3-bit priority/VC/coefficient fields, 4-bit selectors or priorities, 6/7/8-bit thresholds/credits, 12-bit-aligned base/limit addresses, and single-bit feature enables.

## Dependencies

This chunk depends on the broader generated register-header ecosystem:

- Include consumers need the companion register offset/address macros for `MMEA3_*` and `MMEA4_*`; this chunk only provides shifts and masks.
- Correct use depends on field-preparation/readback helpers elsewhere in the AMDGPU driver, typically helpers that shift values by `__SHIFT` and mask with `_MASK`.
- Semantic correctness depends on ASIC MMHUB 1.7 hardware documentation or the generator source that produced these constants.
- The definitions are part of a continuous generated file; adjacent chunks are required to see complete register families at both boundaries.

## Risks

- Boundary incompleteness: the chunk starts after `MMEA3_ADDRDEC2_BASE_ADDR_SECCS0/1` and ends before the rest of `MMEA4_ADDRNORM_MEGABASE_ADDR1` siblings, so isolated analysis can miss family-wide consistency.
- Generated macro drift: manual edits to a generated mask header could silently desynchronize masks/shifts from hardware register specs or matching address headers.
- Copy/paste symmetry risk: many DRAM/GMI, read/write, and MMEA3/MMEA4 families are nearly identical. A single field-width or mask typo would be hard to detect by visual inspection.
- Write-side risk: consumers that fail to mask shifted values before register writes can corrupt neighboring fields because many registers densely pack unrelated controls.
- Signedness/width risk: masks use `L` suffixes and include high-bit values such as `0x80000000L` and `0xFFFFFFFFL`; consumers should use unsigned-width-safe operations where possible.
- Hardware behavior risk: fields touching request blocking, fatal interrupts, error injection, EDC bypass/propagation, clock overrides, and arbitration throttles can hang, degrade, or mask errors if programmed incorrectly.

## Unresolved Cross-Chunk References

- Previous chunk: `MMEA3_ADDRDEC2_BASE_ADDR_SECCS0` and `MMEA3_ADDRDEC2_BASE_ADDR_SECCS1` immediately precede line 21218 and are needed to complete the secondary chip-select base-address family.
- Previous chunks likely contain the beginning of the `mmhub_ea_mmeadec3` address block and earlier `MMEA3_ADDRDEC*` definitions.
- Next chunk: `MMEA4_ADDRNORM_MEGABASE_ADDR1` continues after line 23554, followed by `MMEA4_ADDRNORM_MEGALIMIT_ADDR1`; those are required to complete the address-normalization mega range started here.
- Later chunks likely continue additional `MMEA4_ADDRNORM_*`, MMEA4 IO/SDP/perf/EDC/misc families, and possibly subsequent address blocks.
- Register address definitions, inclusion guards, file-level provenance, and any generator metadata are outside this chunk.
