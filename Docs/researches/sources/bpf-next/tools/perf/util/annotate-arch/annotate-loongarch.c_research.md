# Research: sources/bpf-next/tools/perf/util/annotate-arch/annotate-loongarch.c

Source group: `group-004545-37a39ea70416`
Grouped report: `Docs/researches/groups/group-004545-37a39ea70416_research.md`

## `sources/bpf-next/tools/perf/util/annotate-arch/annotate-loongarch.c`
- Purpose/integration: LoongArch `perf annotate` arch plug-in; registers mnemonic-specific operand handlers so disassembly lines can be classified as calls, returns, or jumps and linked to symbols.
- Important symbols/deps: `loongarch_call__parse()` parses `#addr <name>` comments into `ops->target`; `loongarch_jump__parse()` resolves branch targets and computes in-function offsets; depends on `disasm.h`, `map.h`, `maps.h`, `symbol.h`, `thread.h`, and shared helpers like `call__scnprintf`, `ret_ops`, `arch__associate_ins_ops`.
- Risks/study notes: parser assumes objdump formatting very tightly; `name = strchr(endptr, '<'); name++;` has no null check, and `if (c++ == NULL)` is fragile pointer handling; mnemonic mapping is heuristic (`bl` call, `jirl` return, selected `b*` ops jump).
