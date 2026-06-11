# Research: sources/binutils-gdb/sim/m32r/cpu.h

Source group: `group-000621-87c6b3f64979`
Grouped report: `Docs/researches/groups/group-000621-87c6b3f64979_research.md`

## `sources/binutils-gdb/sim/m32r/cpu.h`
- Purpose: generated CPU-family definition for `m32rbf`; it defines the simulator-visible hardware state, per-instruction argument buffer layout, and field-extraction macros used by decode/semantic code.
- Important symbols/config: `MAX_LIW_INSNS 2`, `MAX_PARALLEL_INSNS 1` indicate LIW fetch support but no parallel execution for this family. `M32RBF_CPU_DATA` holds `h_pc`, `h_gr[16]`, `h_cr[16]`, `h_accum`, `h_cond`, `h_psw`, backup PSWs, and `h_lock`.
- Register access model: direct macros for simple state (`GET_H_GR`, `SET_H_GR`) but handler-based access for control/stateful registers (`GET_H_CR`, `GET_H_ACCUM`, `GET_H_PSW`), so semantics may depend on side effects outside this header.
- Dependencies: `cgen-engine.h`, `SIM_CPU`, `CGEN_INSN_INT`, `IDESC`, `SCACHE`, and `union sem` come from the CGEN simulator framework; this header is coupled to generated decode/semantic files via `union sem_fields`, `struct argbuf`, and the `EXTRACT_IFMT_*` macros.
- Integration role: this is the ABI between decoder and executor for `m32rbf`; decoded operands are stored in `argbuf.fields.*`, profiling fields are embedded in format structs, and optional `WITH_SCACHE_PBB` adds cached parallel-basic-block bookkeeping even though this family exposes only one parallel insn.
- Risks: pervasive macros and raw register indexing have no visible bounds checks; generated format reuse means incorrect `FLD` selection in decode code would silently alias wrong fields; handler-vs-direct access makes behavior easy to misunderstand during manual edits.
- Study notes: compare this file against `cpux.h`/`cpu2.h` to see architecture-family deltas; `m32rbf_fetch_register`/`store_register` are declared hand-written extension points.
