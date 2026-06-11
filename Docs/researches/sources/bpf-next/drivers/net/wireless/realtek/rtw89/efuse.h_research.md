# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/efuse.h

Source group: `group-002892-78c708595cff`
Grouped report: `Docs/researches/groups/group-002892-78c708595cff_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/efuse.h`
- Purpose: shared efuse declarations for both AX and BE generations.
- Important symbols/configuration:
  - Generic block encoding helpers: `RTW89_EFUSE_BLOCK_ID_MASK`, `RTW89_EFUSE_BLOCK_SIZE_MASK`, `RTW89_EFUSE_MAX_BLOCK_SIZE`.
  - Efuse version constants: `EF_FV_OFSET`, `EF_FV_OFSET_BE_V1`, `EF_CV_MASK`, `EF_CV_INV`.
  - `struct rtw89_efuse_block_cfg` describes a logical block by `offset` and `size`; BE parsing uses this abstraction directly.
  - Declares AX and BE entry points for efuse map parsing, phycap parsing, state conversion, secure-fw metadata reads, and BE ECV readout.
- Dependencies/integration:
  - Includes `core.h`; concrete implementations live in `efuse.c` and `efuse_be.c`.
  - The header is the dispatch layer used by chip-specific code elsewhere to call the correct generation-specific parser.
- Risks:
  - The block-offset encoding is opaque at header level; callers must interpret `offset` with the masks exactly as BE code does.
- Study notes:
  - This file is mostly ABI surface. The important detail is that AX and BE share the same API names but have different internal map formats and power-state handling.
