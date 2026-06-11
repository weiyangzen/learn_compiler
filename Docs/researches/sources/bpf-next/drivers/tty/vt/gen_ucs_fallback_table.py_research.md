# Research: sources/bpf-next/drivers/tty/vt/gen_ucs_fallback_table.py

Source group: `group-003393-1cbc52b60d4c`
Grouped report: `Docs/researches/groups/group-003393-1cbc52b60d4c_research.md`

## `sources/bpf-next/drivers/tty/vt/gen_ucs_fallback_table.py`
- Purpose: generates `ucs_fallback_table.h`, a BMP-only Unicode fallback map for terminal rendering when no glyph exists. Output is a 2-level page/entry table plus a range marker for compact storage.
- Important symbols/config:
  - `DEFAULT_OUT_FILE = "ucs_fallback_table.h"`
  - `RANGE_MARKER = 0x00` marks compressed ranges in page entries.
  - `generate_fallback_map()` walks `0x0080..0xFFFF`, uses `unidecode()` only when transliteration is exactly one ASCII char, then overlays `get_special_overrides()`.
  - `get_special_overrides()` is the policy core: manual mappings for ligatures, arrows, math negations, punctuation, symbols, fullwidth ASCII exclusion, and explicit “drop from table” entries via fallback `0`.
  - `compress_ranges()` compresses only runs of 3+ consecutive offsets with identical fallback.
- Dependencies: Python stdlib `unicodedata`, `argparse`, `collections`, `pathlib`, plus external `unidecode`; optional `importlib.metadata.version()` for version stamping.
- Integration role: feeds `ucs.c`’s `ucs_get_fallback()` with `ucs_fallback_pages[]`, `ucs_fallback_entries[]`, and `UCS_PAGE_ENTRY_RANGE_MARKER`. Script intentionally omits fullwidth ASCII because `ucs.c` handles `0xFF01..0xFF5E` programmatically.
- Risks:
  - Output depends on installed `unidecode` version; generated header is not reproducible unless that dependency is pinned.
  - BMP-only coverage means no non-BMP fallback support.
  - Bare `except:` blocks hide failures and may mask environment issues.
  - `RANGE_MARKER == 0` makes correctness depend on excluded zero-valued entries being fully filtered before emission.
- Study notes: the generated lookup format is optimized for binary search by high byte page, then offset-with-optional-range semantics. Manual overrides are as important as transliteration because the terminal needs single-cell semantic approximations, not full transliterations.
