# Research: sources/bpf-next/fs/nls/nls_cp1251.c

Source group: `group-003626-fce60c3467a1`
Grouped report: `Docs/researches/groups/group-003626-fce60c3467a1_research.md`

## `sources/bpf-next/fs/nls/nls_cp1251.c`
Purpose: Windows Cyrillic codepage module for `"cp1251"`.

Important symbols/configuration: `charset2uni` maps the upper half mostly into Cyrillic `U+0400`–`U+045F`, with punctuation and symbols in the Windows-defined slots. Reverse pages are `page00`, `page04`, `page20`, and `page21`. `charset2lower` / `charset2upper` are filled for Cyrillic and related letters, providing byte-level case conversion.

Dependencies/integration: registered through the generic NLS core under charset `"cp1251"`.

Risks: `page00`’s visible initializer contains repeated `0xbb` in many upper-half entries; because only the prompt content can be used, this looks unusual and is worth double-checking against authoritative generated sources before trusting the reverse map as shown. As elsewhere, unmapped is encoded as zero and `char2uni()` rejects NUL. Case-table correctness is important because Cyrillic mappings are dense and easy to misgenerate.

Study notes: `page04` is the main reverse page because Cyrillic sits in Unicode block `0x04xx`. This file demonstrates the same sparse-page technique scaling cleanly to a mostly contiguous script block.
