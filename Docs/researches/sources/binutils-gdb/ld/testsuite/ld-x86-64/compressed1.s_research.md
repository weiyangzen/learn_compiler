# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/compressed1.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/compressed1.s`
Handwritten/compiled x86-64 DWARF-containing assembly with debug sections, line info, pubnames/pubtypes, aranges, and mergeable `.debug_str`. Function `foo` just jumps to `bar`, but the real purpose is linker handling of compressed/debug sections and relocations among them. Integration is debug info preservation/rewriting. Risk/study: the data-heavy debug sections matter far more than the code.
