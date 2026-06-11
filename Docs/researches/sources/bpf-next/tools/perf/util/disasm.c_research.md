# Research: sources/bpf-next/tools/perf/util/disasm.c

Source group: `group-004550-754b3e0f2853`
Grouped report: `Docs/researches/groups/group-004550-754b3e0f2853_research.md`

## `sources/bpf-next/tools/perf/util/disasm.c`
- Purpose: core perf disassembly/annotation engine that parses instruction text, attaches operand metadata, selects arch-specific instruction semantics, and drives objdump/LLVM/Capstone/raw backends.
- Key pieces: `arch__find()` caches `struct arch` instances by `(e_machine,e_flags)`; `call__parse`, `jump__parse`, `mov__parse`, `lock__parse`, etc. populate `struct ins_operands`; `disasm_line__new()` builds annotated lines; `symbol__disassemble()` chooses raw/object-code/objdump/LLVM/Capstone flows.
- Dependencies/integration: tightly coupled to `annotate`, `map`, `maps`, `symbol`, `thread`, `dso`, `srcline`, `llvm`, `capstone`, `libbfd`, and subprocess execution via `start_command()`.
- Risks/study notes: parsing is highly backend-format-dependent and arch-specific; `symbol__disassemble_objdump()` builds a shell command string, so quoting/prefix handling is delicate; `arch__find()` has a visible null-deref bug in the failure log path (`result->name` when `result == NULL`); powerpc has special raw-instruction handling that bypasses the generic text parser.
