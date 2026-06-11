# Research: sources/bpf-next/fs/nls/nls_cp1250.c

Source group: `group-003626-fce60c3467a1`
Grouped report: `Docs/researches/groups/group-003626-fce60c3467a1_research.md`

## `sources/bpf-next/fs/nls/nls_cp1250.c`
Purpose: Windows Central European/Slavic codepage module for `"cp1250"`.

Important symbols/configuration: `charset2uni` maps CP1250 bytes to Latin Extended-A letters and Windows punctuation. Reverse lookup is split across `page00`, `page01`, `page02`, `page20`, and `page21`. `charset2lower` / `charset2upper` are populated, so this module supports byte-level case transforms for many Latin letters beyond ASCII.

Dependencies/integration: standard NLS registration module; visible to the base layer under charset name `"cp1250"`.

Risks: exact reverse mapping means only codepoints explicitly present in sparse pages encode back; compatibility characters outside those pages fail with `-EINVAL`. As in the other generators, `char2uni()` treats decoded `0x0000` as invalid. The case tables are hand-generated data-heavy surfaces and a likely source of subtle regressions if regenerated incorrectly.

Study notes: this file is a good example of a nontrivial single-byte charset with real case-folding support, unlike the Mac files here. Reviewing `page01` and `page02` shows how most Latin Extended-A/B letters are packed into sparse high-byte tables.
