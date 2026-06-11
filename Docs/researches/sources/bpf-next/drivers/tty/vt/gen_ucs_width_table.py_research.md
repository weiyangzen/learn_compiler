# Research: sources/bpf-next/drivers/tty/vt/gen_ucs_width_table.py

Source group: `group-003393-1cbc52b60d4c`
Grouped report: `Docs/researches/groups/group-003393-1cbc52b60d4c_research.md`

## `sources/bpf-next/drivers/tty/vt/gen_ucs_width_table.py`
- Purpose: generates `ucs_width_table.h`, splitting Unicode into zero-width and double-width interval tables for runtime width classification.
- Important symbols/config:
  - `KNOWN_ZERO_WIDTH`, `EMOJI_ZERO_WIDTH`, `REGIONAL_INDICATORS`, `EMOJI_RANGES` encode policy overrides beyond raw Unicode East Asian Width.
  - `create_width_tables()` scans full Unicode `0x0..0x10FFFF`, classifies combining marks and `Cf` as width 0, EAW `F/W` as width 2, most others as width 1, then overlays emoji-specific width policy.
  - `write_tables()` splits ranges into BMP/non-BMP arrays of `ucs_interval16`/`ucs_interval32`.
- Dependencies: Python stdlib `unicodedata`, `argparse`, `pathlib`.
- Integration role: `ucs.c` includes the generated header and answers `ucs_is_zero_width()` / `ucs_is_double_width()` via binary search; `vt.c` relies on those functions when laying out Unicode text.
- Risks:
  - Width policy intentionally diverges from pure Unicode properties for emoji; compatibility with other terminals depends on this heuristic staying aligned with real-world expectations.
  - Treating all `Cf` as zero-width is a simplification tied to lack of bidi/shaping support.
  - Full-range scan is expensive at generation time but acceptable as an offline step.
- Study notes: the script distinguishes stored policy from Unicode defaults. Regional indicators are forced single-width so paired flags render as combined width 2 at a higher semantic level.
