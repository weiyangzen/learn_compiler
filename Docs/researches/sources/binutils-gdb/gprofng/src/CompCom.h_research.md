# Research: sources/binutils-gdb/gprofng/src/CompCom.h

Source group: `group-000464-3365febaddf6`
Grouped report: `Docs/researches/groups/group-000464-3365febaddf6_research.md`

## `sources/binutils-gdb/gprofng/src/CompCom.h`
- Purpose: declares compiler-commentary parsing/formatting types.
- Important symbols: `CompComment` holds ELF/section state and exposes `compcom_open()` plus `compcom_format()`; `ComC` is a simple record for one rendered comment with section/type/visibility/line/text.
- Dependencies: `comp_com.h` for binary layout types like `compmsg`; forward dependency on `Elf`; callback typedef `CheckSrcName`.
- Integration role: lightweight interface used by source/disassembly annotation code without exposing the section-walking details.
- Risks: all internal buffers are raw pointers into section storage, so lifetime depends on the backing ELF data remaining valid.
- Study notes: `ComC` owns `com_str` and frees it in the destructor; `CompComment` itself does not show deep ownership of parsed arrays because it references in-place section data.
