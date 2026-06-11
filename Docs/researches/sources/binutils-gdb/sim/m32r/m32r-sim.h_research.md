# Research: sources/binutils-gdb/sim/m32r/m32r-sim.h

Source group: `group-000622-08ee947958c3`
Grouped report: `Docs/researches/groups/group-000622-08ee947958c3_research.md`

## `sources/binutils-gdb/sim/m32r/m32r-sim.h`
Purpose: shared m32r simulator support header collecting register numbering, helper prototypes, profiling state, trap constants, and CPU-arch private data layout.

Important symbols/configuration: GDB register numbers (`PSW_REGNUM`, `PC_REGNUM`, `ACCL_REGNUM`, etc.), `m32r_decode_gdb_ctrl_regnum`, accessor macros `GET_H_CR/SET_H_CR`, `GET_H_PSW/SET_H_PSW`, `GET_H_ACCUM/SET_H_ACCUM`, profiling struct `M32R_MISC_PROFILE`, trap/exception addresses like `EIT_TRAP_BASE_ADDR` and `EIT_RESET_ADDR`, and `struct m32r_sim_cpu` with conditional `cpu_data` selected by `WANT_CPU_*`.

Dependencies: assumes CGEN-generated CPU data types (`M32RBF_CPU_DATA`, `M32RXF_CPU_DATA`, `M32R2F_CPU_DATA`) and many simulator macros/types from included headers. Uses `symcat.h` for token concatenation.

Integration role: this is the glue layer between handwritten support code and generated CPU-specific code. It normalizes common helper declarations across cores and exposes profiling/device/trap facilities used by the runtime and main loops.

Risks: the conditional layout of `struct m32r_sim_cpu` depends on `WANT_CPU_*`; comments explicitly warn this is bug-prone because different compilation units see different structure tails. The header also carries workaround prototypes because CGEN fails to emit some of them, so generator changes could break these assumptions.

Study notes: the most important architectural fact here is that the handwritten layer leans heavily on per-core compile-time specialization via `WANT_CPU`, not on one unified runtime-polymorphic CPU struct.
