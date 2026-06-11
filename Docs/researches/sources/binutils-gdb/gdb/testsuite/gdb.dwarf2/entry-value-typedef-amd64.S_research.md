# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/entry-value-typedef-amd64.S

Source group: `group-000386-9df6f7e10a36`
Grouped report: `Docs/researches/groups/group-000386-9df6f7e10a36_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/entry-value-typedef-amd64.S`
Purpose: generated x86-64 ELF/GAS fixture used directly by the test to exercise GDB on real machine code plus compiler-emitted DWARF, not the original C++ source. The executable path is tiny, but the file’s main payload is its hand-preserved debug metadata.

Important symbols/configuration: `_ZL4funcRKi` is the static helper taking `const int &` by Itanium ABI mangling; `main` materializes `1234` on the stack and passes its address. `func` constructs `std::ostringstream`, calls `str()`, allocates and throws a `std::string` exception via `__cxa_allocate_exception` and `__cxa_throw`, and has LSDA/unwind records in `.gcc_except_table`. The file also carries stack protector reads from `%fs:40`, CET `endbr64`, `.cfi_*` unwind directives, `.debug_info/.debug_abbrev/.debug_loc/.debug_str`, and GNU property notes.

Dependencies: strongly tied to GCC 9.4/libstdc++ ABI and GNU assembler syntax. External runtime symbols include `__gxx_personality_v0`, `_Unwind_Resume`, `__cxa_free_exception`, and multiple `std::__cxx11` entry points.

Integration role: this is the ABI- and DWARF-accurate specimen GDB actually debugs. The visible location lists (`.LLST0`, `.LLST1`) and large C++ type graph are the core test asset, especially around the reference parameter and inlined libstdc++ types.

Risks: highly brittle to compiler version, optimization level, target ABI, or libstdc++ namespace/layout changes. The file embeds generated line tables, hardcoded include paths, and enormous debug strings, so regeneration can cause wide diffs unrelated to semantic intent.

Study notes: focus on `_ZL4funcRKi`, `.gcc_except_table`, `.debug_loc`, and the split between executable instructions and DWARF payload. The original source is useful only as provenance; the test value is in the emitted metadata.
