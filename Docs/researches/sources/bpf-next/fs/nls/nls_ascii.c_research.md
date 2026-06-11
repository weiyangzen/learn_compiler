# Research: sources/bpf-next/fs/nls/nls_ascii.c

Source group: `group-003626-fce60c3467a1`
Grouped report: `Docs/researches/groups/group-003626-fce60c3467a1_research.md`

## `sources/bpf-next/fs/nls/nls_ascii.c`
Purpose: minimal ASCII NLS codec module for `"ascii"`.

Important symbols/configuration: `charset2uni` and `page00` only cover 7-bit ASCII (`0x00`–`0x7f`); `page_uni2charset` contains just `page00`. Unlike the Mac modules, `charset2lower` and `charset2upper` are populated for ASCII letter folding (`A-Z`↔`a-z`).

Dependencies/integration: standard NLS table registration under `.charset = "ascii"`.

Risks: byte values `0x80`–`0xff` are not represented in `charset2uni`, so decoding them indexes past the visible initializer and yields zero-filled entries; `char2uni()` will reject them as invalid, which is correct but relies on C zero-initialization. `char2uni()` also rejects byte `0x00` because decoded NUL is treated as invalid by the common helper pattern.

Study notes: this is the smallest self-contained example of the generated table scheme. It is also a good contrast with `nls_base.c`’s built-in `"default"` table, which is byte-identity for all 256 values rather than strict ASCII.
