# Research: sources/bpf-next/fs/nls/nls_cp865.c

Source group: `group-003627-9574364f6445`
Grouped report: `Docs/researches/groups/group-003627-9574364f6445_research.md`

## `sources/bpf-next/fs/nls/nls_cp865.c`
- Purpose: NLS module for Norwegian/Danish codepage 865.
- Important symbols: `charset2uni` resembles cp437-family Western encodings but swaps some symbols for Nordic preferences; reverse tables are `page00/page01/page03/page20/page22/page23/page25`; `table.charset = "cp865"`.
- Dependencies/integration: registered through the generic NLS hooks as `"cp865"`.
- Risks: exact-only reverse lookup means Unicode `¤/«/»/currency` variants must match the historical table exactly; some case mappings have missing partners (`0x00`) or asymmetric behavior.
- Study notes: compare directly with cp861 to see how similar Nordic codepages diverge in a few strategically important high-byte slots.
