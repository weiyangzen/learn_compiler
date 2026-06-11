# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/multi-got-hidden-1.s

Source group: `group-000502-93e816e5d271`
Grouped report: `Docs/researches/groups/group-000502-93e816e5d271_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/multi-got-hidden-1.s`

This is a small MIPS ELF linker test input. Its purpose is to define a code label, mark two externally resolved symbols as hidden, and reference both with `la` so the assembler/linker must materialize their addresses under hidden-symbol visibility rules.

Important symbols and instructions:
- `__init_array_start` and `__init_array_end` are declared with `.hidden`, forcing non-default ELF symbol visibility for these references.
- `sym_3_1:` is the local entry label for this fragment.
- `la $2, __init_array_start` and `la $2, __init_array_end` load symbol addresses into register `$2` using the MIPS `la` pseudoinstruction, which is relevant because expansion/relocation strategy depends on symbol binding and target model.

Dependencies and integration role:
- Depends on MIPS assembler/linker behavior, especially ELF visibility handling and relocation generation for `la`.
- Depends on the final link providing `__init_array_start`/`__init_array_end`, typically linker-defined boundary symbols.
- In the `ld` MIPS testsuite context, this file serves as one input shard for validating hidden-symbol address references, likely around GOT/relocation selection.

Risks and study notes:
- `la` is a pseudoinstruction, so the real emitted sequence is assembler/linker sensitive; that is the main behavior under test.
- Hidden visibility can suppress interposable/global access paths, so this file is useful for checking whether the linker chooses the expected local/non-preemptible relocation treatment.
- The fragment has no prologue, directives for section placement, or symbol definitions for the init-array boundaries, so its meaning is entirely in relocation semantics rather than executable behavior.
