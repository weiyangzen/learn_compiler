# Research: sources/bpftool/src/xlated_dumper.c

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftool/src/xlated_dumper.c`
- Purpose: Disassembles translated BPF instructions into JSON, plain text, and graph-label friendly forms.
- Important symbols/configuration: `kernel_syms_load()/search()`, print callbacks (`print_insn*`), `print_call()`, `print_imm()`, `dump_xlated_json()`, `dump_xlated_plain()`, `dump_xlated_for_graph()`.
- Dependencies/integration: Used by `prog.c`; depends on `/proc/kallsyms`, libbpf’s instruction printer callbacks, BTF line/function info, and `disasm.h`.
- Risks and study notes: Symbol resolution degrades when `kptr_restrict` hides addresses; 64-bit immediate instructions are treated as double-width and skipped on the second slot; graph formatting escapes a limited special-character set manually.
