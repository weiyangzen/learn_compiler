# Research: sources/bpf-next/arch/loongarch/kernel/alternative.c

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/kernel/alternative.c`
- Purpose/keys: runtime/boot-time alternative instruction patching with debug boot param, branch-offset recomputation, NOP padding, and `text_poke_early()` that patches under local IRQ disable then flushes caches.
- Deps/role: uses `struct alt_instr`, LoongArch instruction decoder fields, feature bits, icache/wb flush helpers, and linker-provided alternative sections.
- Risks/notes: explicitly rejects PC-relative instructions in replacements and only handles branch relocation classes it understands; patch ordering is intentional because later alternatives may overwrite earlier ones.
