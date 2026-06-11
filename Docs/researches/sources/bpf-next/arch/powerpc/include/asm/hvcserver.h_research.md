# Research: sources/bpf-next/arch/powerpc/include/asm/hvcserver.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/hvcserver.h`
- Purpose: server-side virtual I/O console partner/connection API.
- Important symbols: `HVCS_CLC_LENGTH`, `struct hvcs_partner_info`, `hvcs_free_partner_info()`, `hvcs_get_partner_info()`, `hvcs_register_connection()`, `hvcs_free_connection()`.
- Dependencies/integration: uses kernel linked lists to return partner info sets.
- Risks/study notes: partner info storage is caller-managed via list nodes and an external scratch buffer pointer in `hvcs_get_partner_info()`.
