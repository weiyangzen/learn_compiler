# Research: sources/bpf-next/arch/csky/abiv2/inc/abi/page.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/abiv2/inc/abi/page.h`
- Purpose: ABI v2 user-page copy helper.
- Key symbols: `copy_user_page()` just `copy_page()`.
- Dependencies/integration: unlike v1, no alias-triggered flush here.
- Risks: correctness assumes v2 cache model handles this elsewhere.
- Study notes: intentionally minimal.
