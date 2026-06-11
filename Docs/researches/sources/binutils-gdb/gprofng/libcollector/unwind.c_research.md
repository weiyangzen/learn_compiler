# Research: sources/binutils-gdb/gprofng/libcollector/unwind.c

Source group: `group-000463-135b0c11daa7`
Grouped report: `Docs/researches/groups/group-000463-135b0c11daa7_research.md`

## `sources/binutils-gdb/gprofng/libcollector/unwind.c`
- Purpose: low-level stack unwinding for gprofng’s collector, with separate implementations for `SPARC`, `Intel`, `Aarch64`, and `RISCV`. It captures native stacks, optionally Java stacks, OpenMP/MPI stacks, and emits deduplicated frame packets.
- Important symbols/config:
  - `FILL_CONTEXT`, `GET_PC/GET_SP/GET_FP`: architecture-specific register extraction and synthetic context capture.
  - `__collector_ext_unwind_init`, `__collector_get_frame_info`, `__collector_getStackTrace`, `__collector_ext_return_address`: main external entry points.
  - `UIDTable`, `compute_uid()`, `__collector_getUID()`: packet deduplication/compression via rolling hashes and a large shared cache.
  - Env vars `GPROFNG_MAX_CALL_STACK_DEPTH` and `GPROFNG_JAVA_MAX_CALL_STACK_DEPTH` clamp native/Java frame depth.
- Dependencies/integration:
  - Tied to collector runtime APIs from `collector.h`, `collector_module.h`, `gp-experiment.h`, `tsd.h`, `memmgr.h`, and packet layouts in `data_pckts.h`.
  - Uses `dlsym()` to discover JVM/OpenMP support hooks and SPARC helper symbols at runtime.
  - Intel path depends on binutils disassembler support (`opcodes/disassemble.h`, `print_insn_i386`) to parse AVX/VEX/EVEX instructions.
- Integration role: this is the collector-side producer of `Frame_packet`/`Uid_packet` data that later powers stack aggregation and symbolization in the analyzer.
- Risks:
  - Multiple global caches (`UIDTable`, Intel/OpenMP caches) are intentionally racy; comments call some races benign, but correctness depends on that assumption.
  - Intel unwind is a handwritten instruction walker with many architecture/JIT special cases; maintenance risk is high whenever new instruction forms or compiler/JVM codegen patterns appear.
  - Visible SPARC `stack_unwind()` body contains duplicated local declarations/initialization blocks; if this reflects the real file, it would be a compile-time defect.
  - Heavy reliance on raw stack memory, signal/ucontext layouts, and ad hoc return-address adjustment makes portability fragile.
- Study notes: follow the control path `__collector_get_frame_info()` -> `stack_unwind()` -> `compute_uid()`, then compare the simple AArch64 unwinder against the much more complex Intel path to understand where architecture cost comes from.
