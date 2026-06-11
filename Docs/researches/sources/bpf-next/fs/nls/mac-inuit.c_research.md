# Research: sources/bpf-next/fs/nls/mac-inuit.c

Source group: `group-003626-fce60c3467a1`
Grouped report: `Docs/researches/groups/group-003626-fce60c3467a1_research.md`

## `sources/bpf-next/fs/nls/mac-inuit.c`
Purpose: NLS module for `"macinuit"`, mainly mapping Mac Inuit bytes to Canadian Aboriginal syllabics plus a few Latin/symbol characters.

Important symbols/configuration: forward table `charset2uni` maps most upper-half bytes into `U+1400`–`U+1676` syllabic codepoints. Reverse encoding uses `page14`, `page15`, and `page16` in addition to basic punctuation pages. `charset2lower` is all `0xff`, while `charset2upper` is all `0xfe`, which is unusual relative to the other modules in this subset.

Dependencies/integration: same `struct nls_table` registration path as the other charset modules; exposed under `.charset = "macinuit"`.

Risks: identical `0x0000`/unmapped ambiguity in the helper functions. The `charset2upper` fill value differs from the common `0xff` pattern, so anyone studying case behavior should verify the core NLS convention before assuming meaning. `char2uni()` ignores `boundlen`, which is common here but still worth noting.

Study notes: this file is the clearest example of the sparse-page reverse lookup design being used for non-Latin blocks. There is effectively no visible case-folding support for the syllabics; the module is mostly pure transliteration data plus registration glue.
