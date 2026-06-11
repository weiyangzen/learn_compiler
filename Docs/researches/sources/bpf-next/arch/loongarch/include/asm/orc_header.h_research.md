# Research: sources/bpf-next/arch/loongarch/include/asm/orc_header.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/orc_header.h`
- Purpose/keys: emits a `.orc_header` section containing a 20-byte `ORC_HASH`.
- Deps/role: depends on generated `asm/orc_hash.h`; used by ORC tooling/runtime to validate unwind entry layout compatibility.
- Risks/notes: hash mismatch breaks ORC consumer/producer compatibility; this is build-pipeline glue, not runtime logic.
