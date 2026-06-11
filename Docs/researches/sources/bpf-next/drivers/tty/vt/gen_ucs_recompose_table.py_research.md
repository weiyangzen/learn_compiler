# Research: sources/bpf-next/drivers/tty/vt/gen_ucs_recompose_table.py

Source group: `group-003393-1cbc52b60d4c`
Grouped report: `Docs/researches/groups/group-003393-1cbc52b60d4c_research.md`

## `sources/bpf-next/drivers/tty/vt/gen_ucs_recompose_table.py`
- Purpose: generates `ucs_recompose_table.h`, mapping `(base, combining mark)` BMP pairs to precomposed BMP code points for terminal-side recomposition.
- Important symbols/config:
  - `COMMON_RECOMPOSITION_PAIRS` is the default curated table for common Latin/Greek/Cyrillic cases.
  - `collect_all_recomposition_pairs()` derives all simple canonical 2-part decompositions from `unicodedata.decomposition()`, excluding compatibility decompositions and non-BMP values.
  - `validate_common_pairs()` checks that curated common pairs still match current Unicode data.
  - `generate_recomposition_table(use_full_list=False)` emits sorted `ucs_recomposition_table[]` and boundary macros `UCS_RECOMPOSE_{MIN,MAX}_{BASE,MARK}` for fast rejection in C.
- Dependencies: Python stdlib `unicodedata`, `argparse`, `textwrap`, `pathlib`.
- Integration role: `ucs.c` uses the generated sorted table with binary search in `ucs_recompose()`. `vt.c` then uses `ucs_recompose()` during zero-width combining mark handling.
- Risks:
  - BMP-only design is deliberate for `u16` storage; non-BMP recomposition is impossible here.
  - Unicode database changes can break validation of the hand-curated common list.
  - Default mode favors smaller tables over completeness; behavior differs materially from `--full`.
- Study notes: this generator enforces a strong contract between Python Unicode data and kernel table contents. The boundary macros are a small but important runtime optimization before binary search.
