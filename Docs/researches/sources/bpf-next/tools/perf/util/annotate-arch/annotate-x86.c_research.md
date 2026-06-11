# Research: sources/bpf-next/tools/perf/util/annotate-arch/annotate-x86.c

Source group: `group-004545-37a39ea70416`
Grouped report: `Docs/researches/groups/group-004545-37a39ea70416_research.md`

## `sources/bpf-next/tools/perf/util/annotate-arch/annotate-x86.c`
- Purpose/integration: Main x86 annotation backend; provides a sorted mnemonic table, CPUID-based macro-fusion heuristics, and a large DWARF-backed instruction-state tracker used by typed memory annotation.
- Important symbols/deps: `x86__instructions[]` maps mnemonics to `mov/call/jump/ret/lock/...` ops; `x86__cpuid_parse()` selects `amd__ins_is_fused()` vs `intel__ins_is_fused()`; `update_insn_state_x86()` tracks register/stack/global/per-cpu types across `call/add/sub/lea/mov` and invalidates pointer state on destructive ALU ops; depends heavily on `annotate-data.h`, `disasm.h`, `map.h`, `dso.h`, `symbol.h`, `string2.h`.
- Risks/study notes: logic is intentionally x86/Linux-kernel specific in places (`%gs:40` canary, percpu via `%gs`, caller-saved register set, DWARF reg numbers); many string-prefix checks mean behavior follows disassembler spelling closely; debug build asserts the instruction table remains sorted.
