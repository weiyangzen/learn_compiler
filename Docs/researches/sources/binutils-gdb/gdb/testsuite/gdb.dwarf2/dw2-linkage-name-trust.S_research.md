# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-linkage-name-trust.S

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-linkage-name-trust.S`
This assembly supplies C++ DWARF describing class `C`, variable `c`, and a member subprogram whose source name is `membername` but whose `DW_AT_MIPS_linkage_name` is plain `"f"`. It depends on `cu_text_start`/`cu_text_end` from the companion C++ file and data symbol `c` defined here. Integration role is to test whether GDB trusts linkage names when mapping methods to symbols. Risk/study note: source-level names and binary names are intentionally inconsistent, so the debugger’s name-resolution policy is the whole subject.
