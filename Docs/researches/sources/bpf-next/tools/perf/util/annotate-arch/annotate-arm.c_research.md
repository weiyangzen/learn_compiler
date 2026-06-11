# Research: sources/bpf-next/tools/perf/util/annotate-arch/annotate-arm.c

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/util/annotate-arch/annotate-arm.c`
Purpose: ARM architecture-specific instruction classification for annotation.

Important symbols/configuration: `struct arch_arm` stores compiled regexes; `arm__associate_instruction_ops()` maps mnemonics to `call_ops` or `jump_ops`; `arch__new_arm()` sets comment/skip chars and compiles regexes for conditional `bl`/`b` forms.

Dependencies/integration: depends on generic annotation/disasm infra and regex library.

Risks: regex compile failure sets `errno = SYMBOL_ANNOTATE_ERRNO__ARCH_INIT_REGEXP`; instruction classification is regex-based and only covers call/jump cases.

Study notes: look at the `ARM_CONDS` regex to see exactly which mnemonics are recognized.
