## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield header for MMHUB 9.4.1. It defines `#define` constants for register field shifts and masks, using the common `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming pattern. There are no functions, types, includes, or executable logic in the visible chunk.

Important visible register groups:

- `MMEA3_ADDRDEC*`: address decoder fields for MMEA3, including base address enable/address fields, address masks, address layout config, bank/row/column selection, rank-map selection, secondary chip-select variants, and global hash interleave controls for DRAM/GMI.
- `MMEA3_IO_*`: IO read/write client-to-group maps, combine flush timers, group burst limits, priority aging/queuing/fixed/urgency coefficients, urgency masking by CID, and priority quantization thresholds.
- `MMEA3_SDP_*`: SDP arbitration, priority, credit, tag reserve, virtual-channel credit reserve, request controls, latency sampling, perf counter config/result controls, and miscellaneous behavior toggles.
- `MMEA3_EDC_*` / `MMEA3_DSM_*`: error detection/correction counters, EDC mode/status, and diagnostic/error injection controls for DRAM/GMI/IO command/data/page memories.
- `MMEA4_*`: start of `addressBlock: mmhub_ea_mmeadec4`, mirroring many arbitration and priority structures for DRAM and GMI read/write paths.

The constants encode hardware ABI: shifts specify field bit offsets, masks specify the field width and position within 32-bit registers. Typical widths visible include 1-bit flags, 2-bit CID/group fields, 3-bit priority coefficients, 4-bit nibble selectors, 5-bit bank/channel limits, 6/7/8-bit counters or thresholds, and full 32-bit perf counter low words.

Dependencies are implicit: consumers must combine these macros with matching register address definitions from other MMHUB headers and AMDGPU register access helpers. This file itself does not declare the registers’ addresses or provide read/modify/write helpers.

Integration role: this header is meant to be included by AMD GPU driver code that programs MMHUB memory address decoding, arbitration, QoS/priority, performance counters, clock gating, and error handling. Correctness depends on exact mask/shift agreement with the ASIC register specification.

Risks and study notes:

- The chunk begins and ends mid-file; the first visible line is incomplete, and the final `MMEA4_GMI_RD_PRI_URGENCY` definition is cut off.
- Because these are raw hardware register definitions, any incorrect mask, shift, or copy/paste mismatch can silently corrupt MMHUB programming.
- Many blocks are highly repetitive across `ADDRDEC1/2`, `CS01/CS23`, DRAM/GMI, read/write, and MMEA3/MMEA4; review changes mechanically against the register spec rather than by visual inspection alone.
- Masks with high bits set, such as `0x80000000L`, use `L` suffixes; downstream code should use unsigned-safe operations where sign-extension could matter.
