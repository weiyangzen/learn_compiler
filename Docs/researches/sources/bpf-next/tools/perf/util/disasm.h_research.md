# Research: sources/bpf-next/tools/perf/util/disasm.h

Source group: `group-004550-754b3e0f2853`
Grouped report: `Docs/researches/groups/group-004550-754b3e0f2853_research.md`

## `sources/bpf-next/tools/perf/util/disasm.h`
- Purpose: shared types and APIs for disassembly, annotation, instruction classification, and arch plug-ins.
- Key pieces: `struct arch` describes objdump syntax and arch callbacks; `struct ins`/`ins_ops` define per-mnemonic parse/print behavior; `struct ins_operands` is a tagged-by-convention union for source/target, locked ops, or jump metadata; `struct annotate_args` carries per-symbol context.
- Dependencies/integration: used by generic code and arch-specific `arch__new_*` implementations, with optional DWARF type-state hooks under `HAVE_LIBDW_SUPPORT`.
- Risks/study notes: `ins_operands` overlays multiple interpretations, so callers must only read fields valid for the chosen `ins_ops`; instruction lookup can lazily associate new ops via `associate_instruction_ops`.
