# Research: sources/bpf-next/fs/nls/nls_cp863.c

Source group: `group-003627-9574364f6445`
Grouped report: `Docs/researches/groups/group-003627-9574364f6445_research.md`

## `sources/bpf-next/fs/nls/nls_cp863.c`
- Purpose: NLS module for Canadian French codepage 863.
- Important symbols: `charset2uni` emphasizes French accented letters and punctuation, with DOS graphics/symbols; reverse tables are `page00/page01/page03/page20/page22/page23/page25`; `table.charset = "cp863"`.
- Dependencies/integration: normal module lifecycle, exported under `"cp863"`.
- Risks: some characters that look common in modern French typography are absent because reverse mapping is limited to legacy exact repertoire; casing arrays have locale-specific pairings but no Unicode-normalization support.
- Study notes: compare against cp850: both are Western European, but byte assignments differ enough that filesystem code must use the exact requested charset.
