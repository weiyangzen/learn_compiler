# Research: sources/bpf-next/arch/alpha/include/asm/err_ev7.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/err_ev7.h`
Purpose: EV7 PAL logout/environmental subpacket schemas and collection helpers. Key symbols: `ev7_pal_*_subpacket` structs, `ev7_lf_env_index()`, `ev7_lf_subpackets`. Depends on `el_timestamp`, `EL_TYPE__PAL__*` constants, and `BUG_ON`; role is decoding EV7 error-log subpackets into typed views. Risks/study: `ev7_lf_env_index()` enforces type-range assumptions at runtime, and structure layouts must match firmware records exactly.
