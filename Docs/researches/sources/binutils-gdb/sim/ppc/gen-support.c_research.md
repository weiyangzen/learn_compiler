# Research: sources/binutils-gdb/sim/ppc/gen-support.c

Source group: `group-000638-cc2c80eeabe3`
Grouped report: `Docs/researches/groups/group-000638-cc2c80eeabe3_research.md`

## `sources/binutils-gdb/sim/ppc/gen-support.c`
- Purpose/integration: generates support helper declarations/definitions from parsed support/internal function entries, distinct from instruction semantics.
- Important symbols/risks/study notes: `gen_support_h` walks functions and optionally inlines `support.c`; `gen_support_c` emits bodies with special handling for `internal` functions, which are forced to use semantic-style signatures and must longjmp. Risk: support function ABI depends on metadata fields such as `function_type`, `function_param`, and `insn_flags`.
