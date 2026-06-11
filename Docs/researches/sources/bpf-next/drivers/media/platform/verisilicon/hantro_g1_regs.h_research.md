# Research: sources/bpf-next/drivers/media/platform/verisilicon/hantro_g1_regs.h

Source group: `group-002224-727c11557760`
Grouped report: `Docs/researches/groups/group-002224-727c11557760_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/hantro_g1_regs.h`
Register and bitfield map for the G1 decoder/postprocessor block.

- Purpose:
  - Encodes the hardware ABI for G1-family decode and PP programming.
- Important symbols/configuration:
  - Core interrupt/config registers: `G1_REG_INTERRUPT`, `G1_REG_CONFIG`, `G1_REG_SOFT_RESET`.
  - H.264-centric controls: `G1_REG_DEC_CTRL0..6`, ref-list/address registers, `G1_REG_ADDR_QTABLE`, `G1_REG_ADDR_DIR_MV`.
  - Postproc register block: `G1_REG_PP_*`.
  - Many registers are multiplexed across codecs; identical addresses have multiple macro names for different decode modes.
- Dependencies:
  - `BIT`/`GENMASK`; consumers use both direct macros and `struct hantro_reg` descriptors built from these offsets.
- Integration role:
  - Low-level hardware contract used by G1 codec backends and G1 postprocessing.
- Risks/study notes:
  - Alias-heavy definitions mean the same bit positions carry different semantic names across codecs; audits must stay mode-aware.
  - Several “old style” packed macros are write-only conveniences; reading code usually requires cross-checking with the programming sequence in each codec backend.
