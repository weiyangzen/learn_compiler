# Research: sources/bpf-next/fs/nls/mac-iceland.c

Source group: `group-003626-fce60c3467a1`
Grouped report: `Docs/researches/groups/group-003626-fce60c3467a1_research.md`

## `sources/bpf-next/fs/nls/mac-iceland.c`
Purpose: NLS codec module for Apple `"maciceland"` encoding.

Important symbols/configuration: same generated structure as other Mac tables: `charset2uni`, sparse reverse pages (`page00`, `page01`, `page02`, `page03`, `page20`, `page21`, `page22`, `page25`, `pagef8`), `page_uni2charset`, and `table`. Notable data points are Icelandic letters (`Ð/ð`, `Þ/þ`, `Ý/ý`) and Apple private-use `U+F8FF` mapped through `pagef8`.

Dependencies/integration: standard NLS module lifecycle through `register_nls()` and `module_init/module_exit`. The codec is named `"maciceland"` in `table.charset`.

Risks: same sentinel design as neighboring files: zero means “unmapped”, so NUL cannot round-trip through the generic helpers. Case tables are all `0xff`, unlike ASCII-like modules, so byte-level case conversion is absent despite the charset containing caseful Latin letters.

Study notes: compared with `mac-roman`, this file replaces some Western/MacRoman slots with Icelandic-specific letters while keeping much of the same punctuation/symbol layout. `page25` supports `U+25CA`; `pagef8` exists only for the Apple logo mapping.
