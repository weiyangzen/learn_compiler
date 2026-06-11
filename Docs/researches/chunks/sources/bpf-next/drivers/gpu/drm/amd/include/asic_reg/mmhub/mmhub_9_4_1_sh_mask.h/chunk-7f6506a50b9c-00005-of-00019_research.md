## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield header for the `mmhub_9_4_1` MMHUB address/arbiter block. It defines C preprocessor constants for register field shifts and masks, with naming shaped as:

`REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`

The visible section covers MMHUB MMEA address normalization, address decoding, arbitration, priority, performance counter, EDC/error, DSM, and clock-control fields.

Important symbol groups:

- `MMEA0_ADDRNORM*`: address normalization controls for DRAM/GMI, including high-address offset, DRAM/GMI holes, NP2 channel config, global hash interleave controls, and address-decoder selection.
- `MMEA0_ADDRDEC*`: DRAM/GMI address decode configuration for channel/bank/chip-select mapping. Repeated `ADDRDEC0`, `ADDRDEC1`, and `ADDRDEC2` blocks define base addresses, masks, row/column/bank selectors, RM selectors, secondary chip-select handling, and harvest controls.
- `MMEA0_ADDRDECDRAM_*` and `MMEA0_ADDRDECGMI_*`: hashing controls for bank, pseudo-channel, chip-select, and harvest behavior. Fields include `XOR_ENABLE`, `COL_XOR`, `ROW_XOR`, `BANK_XOR`, and forced bank bits.
- `MMEA0_IO_*`: I/O read/write client-to-group maps, group burst limits, combine flush timers, priority aging/queueing/fixed/urgency coefficients, urgency masks, and priority quantization thresholds.
- `MMEA0_SDP_*`: SDP arbiter, priority, credit, tag reserve, VC credit reserve, and request-control fields. These configure DRAM/GMI/IO arbitration, burst limits, virtual-channel behavior, and request override behavior.
- `MMEA0_PERFCOUNTER*`: performance counter low/high registers and config/result-control fields, including counter select, trigger, enable, clear, mode, and saturation behavior.
- `MMEA0_EDC*`, `MMEA0_ERR_STATUS`, `MMEA0_DSM*`: error detection/correction counts, error status bits, DSM irritator/single-write controls, and error injection delay/enable fields.
- `MMEA0_CGTT_CLK_CTRL`, `MMEA0_MISC`, `MMEA0_MISC2`: clock-gating/test controls and miscellaneous arbitration/link-manager behavior.
- `MMEA1_*`: start of a second address block, marked by `// addressBlock: mmhub_ea_mmeadec1`, with DRAM read/write client grouping, group-to-VC mapping, lazy accumulation, CAM depth/reorder controls, page burst, and DRAM priority fields.

Dependencies and integration role:

- This is not executable logic; it is a hardware ABI-style constant map used by AMDGPU C code to compose and extract MMIO register fields.
- It likely pairs with a companion offset/address header for the same ASIC block; this file only provides shift/mask definitions visible in the chunk.
- Downstream users are expected to combine masks and shifts with register read/write helpers, preserving exact numeric values.

Risks:

- Any incorrect mask or shift silently corrupts hardware register programming.
- Many repeated blocks differ only by prefix/index (`MMEA0` vs `MMEA1`, `ADDRDEC0/1/2`, DRAM vs GMI, RD vs WR), so copy/paste or generator drift is hard to spot manually.
- Several fields occupy high bits such as `0x80000000L`; users should avoid signed-int assumptions and use appropriately unsigned register types.
- The chunk begins mid-file with a partial-looking symbol line, so surrounding context such as include guards and earlier defines is unavailable here.

Study notes:

- Treat this as an ASIC contract, not hand-authored business logic.
- The repeated map patterns are useful for learning the hardware model: clients map to four groups, groups map to virtual channels, and arbitration priority is shaped through aging, fixed, urgency, queueing, and quantization registers.
- Address decode fields show how DRAM/GMI physical layout is parameterized: chip selects, banks, rows, columns, row-mode bits, bank groups, hashing, holes, and interleave controls.
- Error/EDC and DSM sections are especially relevant for reliability, diagnostics, and fault-injection tooling.
