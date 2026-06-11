# Research: sources/binutils-gdb/sim/m32r/cpux.h

Source group: `group-000621-87c6b3f64979`
Grouped report: `Docs/researches/groups/group-000621-87c6b3f64979_research.md`

## `sources/binutils-gdb/sim/m32r/cpux.h`
- Purpose: generated CPU-family header for `m32rxf`, broadly similar to `m32r2f` but without the extra `parexec` block shown in `cpu2.h`.
- Important symbols/config: `MAX_PARALLEL_INSNS 2`; `M32RXF_CPU_DATA` includes `h_accums[2]`; handler-based access is used for CR, PSW, and accumulators.
- Dependencies: `cgen-engine.h` and the surrounding CGEN simulator types/macros; decode/semantic coupling happens through `union sem_fields`, `argbuf`, and extraction macros.
- Integration role: defines the execution ABI for the `m32rxf` decoder/semantics, including operand storage for accumulator-aware instructions like `rac_dsi`, `machi_a`, `mvfachi_a`, `mvtachi_a`.
- Risks: macro-heavy generated code, repeated format layouts, and unchecked register indexing again make manual modification error-prone.
- Study notes: compared with `cpu2.h`, this header has the same main state additions (`h_accums[2]`) but lacks the visible queued-output `parexec` struct in the provided text, suggesting different organization of parallel-exec support across families/files.
