# Research: sources/bpf-next/fs/nls/mac-romanian.c

Source group: `group-003626-fce60c3467a1`
Grouped report: `Docs/researches/groups/group-003626-fce60c3467a1_research.md`

## `sources/bpf-next/fs/nls/mac-romanian.c`
Purpose: Mac Romanian NLS codec module for `"macromanian"`.

Important symbols/configuration: structurally close to `mac-roman`, but `charset2uni` swaps in Romanian-specific letters: `U+0102/U+0103`, `U+0218/U+0219`, `U+021A/U+021B`. Reverse lookup uses the same family of sparse pages as Mac Roman (`page00`, `page01`, `page02`, `page03`, `page20`, `page21`, `page22`, `page25`, `pagef8`).

Dependencies/integration: standard `struct nls_table table` registered under `.charset = "macromanian"`.

Risks: same helper limitations as the other generated modules: `0x00` doubles as unmapped sentinel, and case tables are entirely `0xff`. This matters more here because Romanian text is caseful but the module does not advertise byte case transforms.

Study notes: compare `page01`/`page02` against `mac-roman`; those are where most Romanian-specific reverse mappings land. The file is otherwise boilerplate registration code around generated tables.
