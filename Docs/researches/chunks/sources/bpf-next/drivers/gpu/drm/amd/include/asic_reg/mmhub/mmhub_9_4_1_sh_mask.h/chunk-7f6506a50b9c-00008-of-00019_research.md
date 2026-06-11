## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`

This chunk is a hardware register bitfield definition header for AMDGPU MMHUB `mmhub_9_4_1`, specifically shift and mask macros for MMEA2 and the beginning of MMEA3 register blocks. It contains no executable logic, only `#define` constants used by driver code to encode/decode 32-bit MMIO register fields.

Important visible symbol families:

- `MMEA2_*`: tail of the MMEA2 block, covering IO client-to-group maps, read/write combine flush timing, priority aging/queuing/fixed/urgency controls, urgency masks per CID, SDP arbitration/priority/credit/tag/VC reserve controls, request control, miscellaneous arbitration/link settings, latency sampling, perf counters, EDC status/count/mode, DSM/error injection controls, clock-gating controls, address decode selection, and EDC count extensions.
- `MMEA3_*`: starts at `// addressBlock: mmhub_ea_mmeadec3`; defines MMEA3 DRAM/GMI read/write client-to-group maps, group-to-VC maps, lazy accumulation controls, CAM/reorder controls, page burst limits, priority policy fields, urgency masks, address normalization windows, DRAM/GMI hole controls, NP2 channel config, bank/misc address decode config, address hash controls, harvest enable bits, and address decoder chip-select base/mask/config/select fields.
- Naming convention is consistent: `REGISTER__FIELD__SHIFT` gives the bit offset, and `REGISTER__FIELD_MASK` gives the corresponding bit mask. Many repeated structures use fixed-width packing patterns: 2-bit CID group fields, 3-bit coefficients/VCs, 4-bit priorities, 5/6/7/8-bit limits, and full 32-bit CID masks.

Dependencies are implicit C preprocessor use by AMDGPU driver source files and likely paired register-offset headers. This file depends on hardware documentation/code generation correctness rather than local functions or types. The `L` suffix on masks makes constants long integer literals, relevant for C bit operations but still intended for 32-bit register values.

Integration role: these macros are the low-level ABI between driver code and MMHUB hardware registers. Runtime code can compose values with shifts/masks or extract fields after MMIO reads. Because the file describes silicon register layouts, downstream code should not reinterpret field widths or invent alternate masks.

Risks and caveats:

- The chunk begins mid-definition and ends mid-`MMEA3_ADDRDEC0_COL_SEL_LO_CS23`, so this is only a partial view.
- Any incorrect shift/mask silently programs the wrong hardware field; this can affect memory routing, arbitration, performance counters, EDC behavior, or error injection.
- Repeated register families are easy to edit mechanically but also easy to misalign by one bit; preserving generated structure matters.
- Some fields expose error injection, EDC bypass/mode, clock gating, request override, and address decode controls, so misuse can create severe stability or data-integrity issues.
- No include guard, SPDX header, generator metadata, or users are visible in this chunk, so those cannot be assessed here.

Study notes: read this as a register map, not normal application code. Group related macros by register prefix, verify each field width from mask/shift, and compare read/write or DRAM/GMI variants for intentional differences such as `PAGEBASED_CHAINING` appearing on visible GMI CAM controls and `ALLOW_CHAIN_BREAKING` on `MMEA2_SDP_ARB_GMI`.
