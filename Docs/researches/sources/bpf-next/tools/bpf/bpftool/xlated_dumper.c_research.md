# Research: sources/bpf-next/tools/bpf/bpftool/xlated_dumper.c

Source group: `group-004417-432078b6e5b9`
Grouped report: `Docs/researches/groups/group-004417-432078b6e5b9_research.md`

## `sources/bpf-next/tools/bpf/bpftool/xlated_dumper.c`
- Purpose: reusable helpers for formatting translated BPF instructions, resolving helper/subprog/map immediates, and mapping JIT call addresses to kernel symbols.
- Important symbols: `kernel_syms_load()/search()/destroy()`, `print_call()`, `print_imm()`, `dump_xlated_json()`, `dump_xlated_plain()`, `dump_xlated_for_graph()`.
- Dependencies/integration: consumes `struct dump_data` from `xlated_dumper.h`, `disasm.h` callbacks, libbpf BTF/line-info helpers, and `/proc/kallsyms`. `prog.c` uses it for xlated and CFG/JIT output.
- Risks/study notes: kallsyms parsing and address visibility are fragile under `kptr_restrict`. Instruction iteration handles double-width `LD_IMM64` specially; that control flow is central to understanding correct offset/proto/line-info emission.
