# Research: sources/bpf-next/fs/ntfs/upcase.c

Source group: `group-003634-2753a7da9c9d`
Grouped report: `Docs/researches/groups/group-003634-2753a7da9c9d_research.md`

## `sources/bpf-next/fs/ntfs/upcase.c`
- Purpose: generate the default NTFS uppercase mapping table used for case-insensitive comparisons.
- Important symbols/config:
  - Single exported routine: `generate_default_upcase()`.
  - Table construction is driven by three static datasets: range-add rules, alternating-pair rules, and explicit word overrides.
- Dependencies/integration:
  - Consumed by `super.c` as the global fallback/shared `default_upcase`.
  - Output is UTF-16LE (`__le16`) and sized by `default_upcase_len` from other headers.
- Risks:
  - Hardcoded mapping tables must match NTFS expectations; any mistake changes namespace comparison behavior.
- Study notes:
  - This file is pure table generation; read it alongside `load_and_init_upcase()` in `super.c` and the comparison logic in `unistr.c`.
