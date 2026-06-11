# Research: sources/bcc/src/cc/bcc_debug.cc

Source group: `group-000071-c071ea93fe0d`
Grouped report: `Docs/researches/groups/group-000071-c071ea93fe0d_research.md`

## `sources/bcc/src/cc/bcc_debug.cc`
LLVM/DWARF-based source-annotated disassembler for compiled BPF programs. `SourceDebugger::dump()` builds target MC infrastructure, reconstructs debug sections from `sections_`, opens DWARF line tables, disassembles each function from `ProgFuncInfo`, and emits annotated source/disassembly strings into `src_dbg_fmap_`; `adjustInstSize()` contains a workaround for `ld_pseudo`. Dependencies are deep LLVM MC/DWARF APIs and loader-produced section/function metadata. Risks are high LLVM-version sensitivity, many compile-time `#if LLVM_VERSION_MAJOR` branches, and assumptions about single compile unit / line table availability.
