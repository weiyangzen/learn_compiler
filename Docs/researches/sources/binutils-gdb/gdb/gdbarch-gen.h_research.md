# Research: sources/binutils-gdb/gdb/gdbarch-gen.h

Source group: `group-000310-d94365cf43cc`
Grouped report: `Docs/researches/groups/group-000310-d94365cf43cc_research.md`

## `sources/binutils-gdb/gdb/gdbarch-gen.h`
- Purpose: generated public declaration surface for `gdbarch` accessors, setters, predicates, and hook function typedefs. It is the concrete C/C++ API consumed by GDB core and target-dependent backends.
- Important symbols/configuration: split between pre-initialized info fields (`gdbarch_bfd_arch_info`, `gdbarch_byte_order`, `gdbarch_osabi`, `gdbarch_target_desc`) and target-supplied fields/hooks such as register access, unwinding, breakpoints, corefile support, displaced stepping, memory tagging, SystemTap/DTrace parsing, syscall decoding, and shadow-stack support.
- Dependencies: relies on `struct gdbarch` plus many GDB types declared elsewhere (`frame_info_ptr`, `regcache`, `type`, `objfile`, `ui_file`, `bfd`, `thread_info`, `target_ops`, etc.). It is included by [gdbarch.h](/home/sansha/Github/learn_compiler/sources/binutils-gdb/gdb/gdbarch.h).
- Integration role: this is effectively the generated ABI layer for architecture hooks. Target code calls `set_gdbarch_*` during init; generic code calls `gdbarch_*` wrappers/predicates afterward.
- Risks: manual edits are lost on regeneration; deprecated hooks still exist beside replacements, so readers must distinguish current vs legacy paths; optional hooks use `_p` predicates and must be checked by callers where required.
- Study notes: do not study this file in isolation first. The semantics come from [gdbarch_components.py](/home/sansha/Github/learn_compiler/sources/binutils-gdb/gdb/gdbarch_components.py) and [gdbarch.py](/home/sansha/Github/learn_compiler/sources/binutils-gdb/gdb/gdbarch.py).
