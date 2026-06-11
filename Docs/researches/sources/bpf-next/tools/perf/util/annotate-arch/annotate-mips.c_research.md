# Research: sources/bpf-next/tools/perf/util/annotate-arch/annotate-mips.c

Source group: `group-004545-37a39ea70416`
Grouped report: `Docs/researches/groups/group-004545-37a39ea70416_research.md`

## `sources/bpf-next/tools/perf/util/annotate-arch/annotate-mips.c`
- Purpose/integration: Minimal MIPS classifier that maps branch/jump mnemonics to generic perf instruction ops for annotation rendering and control-flow handling.
- Important symbols/deps: `mips__associate_ins_ops()` uses prefix checks to select `call_ops`, `ret_ops`, or `jump_ops`; `arch__new_mips()` sets `arch->name`, ELF id, comment char `#`, and callback; only direct dependency here is `disasm.h` plus allocator/helpers.
- Risks/study notes: purely mnemonic-prefix driven, so correctness depends on objdump naming conventions; broad `name[0] == 'j' || name[0] == 'b'` fallback may over-classify uncommon instructions.
