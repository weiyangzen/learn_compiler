# Research: sources/bpf-next/tools/objtool/include/objtool/check.h

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/objtool/include/objtool/check.h`
- Purpose: central objtool instruction-analysis interface; defines per-instruction/state data used by CFG, CFI, alternatives, and disassembly paths.
- Important symbols: `struct insn_state` carries CFI plus uaccess/DF/noinstr flags; `struct alt_group` flattens alternative-instruction CFI by byte offset; `struct instruction` is the core decoded-insn record with relocation/call/jump/alt metadata and many analysis flags.
- Dependencies: pulls in `objtool/cfi.h`, `objtool/arch.h`; uses ELF symbol/section/reloc types via forward references; depends on kernel list/hash primitives.
- Integration role: consumed by check/ORC/trace/disassembly code; helper inlines such as `is_jump()`, `insn_call_dest()`, iteration macros, and `insn_func()` normalize common analysis decisions.
- Risks/study notes: bitfields in `struct instruction` are dense and stateful; `alt_group->cfi` sharing means alternative handling depends on correct lifetime/aliasing; `insn_call_dest()` deliberately suppresses dynamic call/jump destinations.
