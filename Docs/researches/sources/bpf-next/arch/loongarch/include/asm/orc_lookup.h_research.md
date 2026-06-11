# Research: sources/bpf-next/arch/loongarch/include/asm/orc_lookup.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/orc_lookup.h`
- Purpose/keys: defines ORC lookup-table geometry with `LOOKUP_BLOCK_ORDER/SIZE` and externs `orc_lookup[]`, `orc_lookup_end[]`, `_stext`, `_etext`.
- Deps/role: shared by ORC unwinder and linker script to accelerate IP-to-ORC-range lookup.
- Risks/notes: block-size tuning trades binary size for unwind speed; kernel text start/stop assumptions matter for correctness.
