# Research: sources/binutils-gdb/gdb/mi/mi-cmd-disas.c

Source group: `group-000329-ae5bd5ed3884`
Grouped report: `Docs/researches/groups/group-000329-ae5bd5ed3884_research.md`

## `sources/binutils-gdb/gdb/mi/mi-cmd-disas.c`
- Purpose: implements `-data-disassemble`.
- Important symbols/config: mutually exclusive input forms are `(file,line[,count])`, `(start,end)`, or `(addr)`; old numeric `mode` 0-5 maps to `gdb_disassembly_flags`; new `--opcodes` and `--source` selectively override mode-0 defaults.
- Dependencies: symbol lookup and PC-range helpers (`lookup_symtab`, `find_pc_for_line`, `find_pc_partial_function`), address evaluation, `gdb_disassembly`.
- Integration role: converts MI’s legacy/modern argument styles into the generic disassembly engine and MI UI output.
- Risks: `--opcodes`/`--source` are only accepted with mode 0; filename/line form disassembles the containing function, not an arbitrary line range; argument validation is strict and easy to trip with mixed forms.
- Study notes: this file captures the compatibility burden of MI disassembly: old mode integers remain first-class, but newer flags partially supersede them.
