# Research: sources/bpf-next/tools/perf/util/annotate-arch/annotate-riscv64.c

Source group: `group-004545-37a39ea70416`
Grouped report: `Docs/researches/groups/group-004545-37a39ea70416_research.md`

## `sources/bpf-next/tools/perf/util/annotate-arch/annotate-riscv64.c`
- Purpose/integration: RISC-V annotation classifier mapping common call/jump/return mnemonics into shared perf operand handlers.
- Important symbols/deps: `riscv64__associate_ins_ops()` treats `jal`, `jr`, and `call` as calls, `ret` as return, and any `j*`/`b*` as jump; `arch__new_riscv64()` installs the callback and `#` comment character; depends only on `disasm.h` plus allocator helpers here.
- Risks/study notes: highly heuristic; mapping `jr` to `call_ops` is broad and may conflate indirect jumps with call-like flow depending on assembler output.
