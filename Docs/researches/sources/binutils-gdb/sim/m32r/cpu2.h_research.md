# Research: sources/binutils-gdb/sim/m32r/cpu2.h

Source group: `group-000621-87c6b3f64979`
Grouped report: `Docs/researches/groups/group-000621-87c6b3f64979_research.md`

## `sources/binutils-gdb/sim/m32r/cpu2.h`
- Purpose: generated CPU-family header for `m32r2f`, extending the base M32R model with parallel-execution and extra accumulator support.
- Important symbols/config: `MAX_PARALLEL_INSNS 2` enables dual-issue modeling. `M32R2F_CPU_DATA` adds `h_accums[2]` beyond the single `h_accum`. `struct parexec` stores queued writeback values for many instruction formats.
- Dependencies: `cgen-engine.h` plus the same CGEN simulator types as `cpu.h`; it is tightly paired with `decode2.c`/semantic code through `union sem_fields`, `argbuf`, extraction macros, and the larger `M32R2F_INSN_TYPE` space.
- Integration role: defines the operand-carrier format for decode and the deferred-result carrier for parallel execution. `struct parexec` is the key extra contract for writeback sequencing in dual-issue mode.
- Risks: much larger surface area than `cpu.h`, with many duplicated format structs and specialized queued outputs. Manual reasoning is harder because semantic inputs (`argbuf.fields`) and queued outputs (`parexec.operands`) are separate representations.
- Study notes: the family-specific additions cluster around accumulator instructions, conditional control flow (`jc`), saturating ops, and store-plus variants. Comparing `union sem_fields` and `struct parexec` shows which instructions can be deferred/written back separately.
