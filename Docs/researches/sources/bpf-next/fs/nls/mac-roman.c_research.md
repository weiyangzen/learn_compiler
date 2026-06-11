# Research: sources/bpf-next/fs/nls/mac-roman.c

Source group: `group-003626-fce60c3467a1`
Grouped report: `Docs/researches/groups/group-003626-fce60c3467a1_research.md`

## `sources/bpf-next/fs/nls/mac-roman.c`
Purpose: canonical Mac Roman NLS codec module for `"macroman"`.

Important symbols/configuration: generated data tables follow the standard pattern, but this file has broader Unicode coverage than some siblings: `page25` for `U+25CA`, `pagef8` for Apple logo `U+F8FF`, and `pagefb` for ligatures `U+FB01`/`U+FB02`. `charset2uni` includes many punctuation/math symbols and common Western European letters.

Dependencies/integration: registered as `"macroman"` via the NLS core APIs. Consumers obtain it through `load_nls("macroman")` in the base layer.

Risks: same unmapped/NUL ambiguity in both directions. Case tables are all `0xff`, so there is no byte-level case conversion metadata even though the charset is Latin-heavy. Exact generated mappings also mean no normalization or compatibility fallback beyond the listed codepoints.

Study notes: this is a useful reference table because several other Mac variants are small modifications of Mac Roman. The presence of `pagefb` shows the reverse-page design can reach into high Unicode blocks when needed.
