# Research: sources/binutils-gdb/gprofng/src/dbe_structs.h

Source group: `group-000473-dd5cb609e14a`
Grouped report: `Docs/researches/groups/group-000473-dd5cb609e14a_research.md`

## `sources/binutils-gdb/gprofng/src/dbe_structs.h`
This header collects analyzer-side shared data structures for typed values, collection parameters, analyzer metadata, path mapping, and load-object expansion. Important symbols are `Sp_lang_code`, `Value`/`TValue` with conversion/comparison methods, `Collection_params` (profiling knobs plus HW counter arrays), address macros (`MAKE_ADDRESS`, `ADDRESS_SEG`, `ADDRESS_OFF`), `AnalyzerInfoHdr`, and metadata helpers like `datatype_t`, `symbol_t`, and `pathmap_t`. Dependencies are `dbe_types.h` and `enums.h`, making this a bridge between raw experiment data and higher-level analyzer models. Risks include Java sync comments on enums, fixed `MAX_HWCOUNT`, packed semantic meaning in integer tags/flags, and mixed C/C++ style declarations in one header.
