# Research: sources/binutils-gdb/gprofng/src/parse.cc

Source group: `group-000476-b85bd1f9610c`
Grouped report: `Docs/researches/groups/group-000476-b85bd1f9610c_research.md`

## `sources/binutils-gdb/gprofng/src/parse.cc`
- Purpose: selected `Experiment` parsing/build-up logic for runtime map records, dynamic functions, hardware counters, Java compiled methods/threads, GC events, samples, and Linux kernel symbol ingestion.
- Important symbols/config: `Experiment::mrec_insert`, `process_*` handlers, `get_dynfunc_lo`, `create_dynfunc`, `func_cmp`, `register_metric`, `process_Linux_kernel_cmd`, plus use of `MapRecord`, `LoadObject`, `Function`, `JMethod`, `JThread`, `GCEvent`, `Sample`.
- Dependencies: core model classes (`DbeSession`, `Experiment`, `Function`, `LoadObject`, `Module`, `Sample`, `Elf`, `PRBTree`, `Emsg`) and utility helpers like `dbe_sprintf`, `GTXT`, `NTXT`.
- Integration role: converts collector/log records into the analyzer’s internal model: load/unload mappings, synthetic functions for gaps, counter metadata, JVM/JIT entities, sample labels, and kernel symbols from `kallmodsyms`.
- Risks: many handlers take ownership of raw `char*` and manually `free` them; sorting `mod->functions` repeatedly may be expensive; kernel symbol parsing is format-sensitive and skips many patterns heuristically; `process_jcm_unload_cmd()` explicitly ignores unload ambiguity due to JVMPI design.
- Study notes: dynamic/static gap filling in `process_fn_load_cmd()` is important for source/disassembly completeness. Hardware-counter registration also mutates `coll_params` and machine model naming, so parsing affects both metrics and UI-visible configuration.
