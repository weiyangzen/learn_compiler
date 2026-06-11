# Research: sources/bpf-next/tools/perf/util/annotate-arch/annotate-sparc.c

Source group: `group-004545-37a39ea70416`
Grouped report: `Docs/researches/groups/group-004545-37a39ea70416_research.md`

## `sources/bpf-next/tools/perf/util/annotate-arch/annotate-sparc.c`
- Purpose/integration: SPARC classifier that recognizes calls/returns/moves and validates integer/register/floating branch condition suffixes before assigning jump ops.
- Important symbols/deps: condition tables live in `is_branch_cond()`, `is_branch_reg_cond()`, and `is_branch_float_cond()`; `sparc__associate_instruction_ops()` strips `cw`/`cx` prefixes and handles `b*`, `br*`, and `fb*`; `arch__new_sparc()` wires it into perf with `#` comments.
- Risks/study notes: condition matching is fully hardcoded and therefore brittle to assembler variants or missed aliases; no operand parsing here, only mnemonic classification.
