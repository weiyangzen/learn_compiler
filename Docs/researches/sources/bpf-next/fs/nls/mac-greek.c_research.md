# Research: sources/bpf-next/fs/nls/mac-greek.c

Source group: `group-003626-fce60c3467a1`
Grouped report: `Docs/researches/groups/group-003626-fce60c3467a1_research.md`

## `sources/bpf-next/fs/nls/mac-greek.c`
Purpose: loadable NLS module for the `"macgreek"` codepage, providing byte↔Unicode translation for filesystem charset handling.

Important symbols/configuration: `charset2uni[256]` is the forward decode table; reverse encoding is split into sparse Unicode pages (`page00`, `page01`, `page03`, `page20`, `page21`, `page22`) indexed through `page_uni2charset[256]`. `uni2char()` and `char2uni()` are the only conversion routines exported through `table`. `charset2lower` and `charset2upper` are entirely `0xff`, so this module effectively provides no per-byte case folding data.

Dependencies/integration: depends on `<linux/nls.h>` registration hooks and plugs into the core through `register_nls()` / `unregister_nls()`. Integration surface is the `struct nls_table table` with `.charset = "macgreek"`.

Risks: reverse tables use `0x00` as “unmapped”, so U+0000 cannot be distinguished from unmapped in `uni2char()`, and `char2uni()` rejects byte `0x00` because decoded `0x0000` is treated as invalid. `boundlen` is checked only for `uni2char()`, not used in `char2uni()`. No case tables means consumers needing case-insensitive matching must rely on other logic.

Study notes: mappings are heavily Greek-specific in `page03`, with punctuation/symbol coverage in `page20`/`page21`/`page22`. The file is fully generated data plus a minimal registration wrapper.
