# Research: sources/bpf-next/lib/crypto/mips/poly1305-mips.pl

Source group: `group-003961-bc2fe1ffc320`
Grouped report: `Docs/researches/groups/group-003961-bc2fe1ffc320_research.md`

## `sources/bpf-next/lib/crypto/mips/poly1305-mips.pl`
- Purpose: Perl generator that emits MIPS assembly for Poly1305 init/block/emit routines across multiple ABIs.
- Important symbols/config: `$flavour` controls `o32/n32/64/nubi32/nubi64`; emits either 64-bit or 32-bit code paths; handles endianness via `MIPSEB`; exports generated `poly1305_init`, `poly1305_blocks`, `poly1305_emit`.
- Dependencies/integration: intended to generate assembly consumed with `mips/poly1305.h`; contains ABI-specific register conventions and uses MIPS multiply variants depending on ISA level.
- Risks/study notes: this is source-of-truth codegen, not runtime logic. Any manual patch must respect both Perl templating and produced assembly semantics. Kernel symbol renaming to `poly1305_block_init` under `__KERNEL__` is easy to miss.
