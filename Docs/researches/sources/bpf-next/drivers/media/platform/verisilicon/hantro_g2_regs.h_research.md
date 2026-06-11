# Research: sources/bpf-next/drivers/media/platform/verisilicon/hantro_g2_regs.h

Source group: `group-002224-727c11557760`
Grouped report: `Docs/researches/groups/group-002224-727c11557760_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/hantro_g2_regs.h`
Register/bitfield descriptor map for the G2 decoder family.

- Purpose:
  - Defines both raw register offsets and `struct hantro_reg` descriptors for masked field programming.
- Important symbols/configuration:
  - `G2_DEC_REG()` builds compile-time `struct hantro_reg`.
  - Decoder mode constants: `HEVC_DEC_MODE`, `VP9_DEC_MODE`.
  - Descriptor families for interrupts, swaps, picture geometry, HEVC ref lists/POCs, VP9 segmentation/filter state, scaling, bus/burst, and output addresses.
  - Raw address macros: `G2_OUT_*`, `G2_REF_*`, `G2_STREAM_ADDR`, `G2_TILE_*`, `G2_VP9_*`.
- Dependencies:
  - Includes `hantro.h` for `struct hantro_reg`.
- Integration role:
  - Central hardware ABI for all G2 backends and G2 postprocessing.
- Risks/study notes:
  - There are “legacy” and current register-field definitions side by side (`*_old` vs new fields), and variants select between them.
  - HEVC and VP9 reuse overlapping address space and register words under different mode interpretations.
