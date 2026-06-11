## `sources/binutils-gdb/sim/m32r/cpu.h`
- Purpose: generated CPU-family definition for `m32rbf`; it defines the simulator-visible hardware state, per-instruction argument buffer layout, and field-extraction macros used by decode/semantic code.
- Important symbols/config: `MAX_LIW_INSNS 2`, `MAX_PARALLEL_INSNS 1` indicate LIW fetch support but no parallel execution for this family. `M32RBF_CPU_DATA` holds `h_pc`, `h_gr[16]`, `h_cr[16]`, `h_accum`, `h_cond`, `h_psw`, backup PSWs, and `h_lock`.
- Register access model: direct macros for simple state (`GET_H_GR`, `SET_H_GR`) but handler-based access for control/stateful registers (`GET_H_CR`, `GET_H_ACCUM`, `GET_H_PSW`), so semantics may depend on side effects outside this header.
- Dependencies: `cgen-engine.h`, `SIM_CPU`, `CGEN_INSN_INT`, `IDESC`, `SCACHE`, and `union sem` come from the CGEN simulator framework; this header is coupled to generated decode/semantic files via `union sem_fields`, `struct argbuf`, and the `EXTRACT_IFMT_*` macros.
- Integration role: this is the ABI between decoder and executor for `m32rbf`; decoded operands are stored in `argbuf.fields.*`, profiling fields are embedded in format structs, and optional `WITH_SCACHE_PBB` adds cached parallel-basic-block bookkeeping even though this family exposes only one parallel insn.
- Risks: pervasive macros and raw register indexing have no visible bounds checks; generated format reuse means incorrect `FLD` selection in decode code would silently alias wrong fields; handler-vs-direct access makes behavior easy to misunderstand during manual edits.
- Study notes: compare this file against `cpux.h`/`cpu2.h` to see architecture-family deltas; `m32rbf_fetch_register`/`store_register` are declared hand-written extension points.

## `sources/binutils-gdb/sim/m32r/cpu2.c`
- Purpose: generated accessor wrappers for `m32r2f` CPU state.
- Important symbols: `m32r2f_h_*_get/set` for PC, GRs, CRs, accumulators (`h_accum`, `h_accums[2]`), condition bit, PSW, backup PSWs, and lock bit.
- Dependencies: `sim-main.h` provides `SIM_CPU`/`CPU(...)`; `cgen-ops.h` supplies core CGEN helpers. The file assumes `WANT_CPU m32r2f`/`WANT_CPU_M32R2F` to select the right generated definitions.
- Integration role: these wrappers are the concrete implementations behind the cover-function declarations in `cpu2.h`, and they normalize access so external simulator code can touch register state without depending on raw struct layout.
- Risks: getters/setters are mechanically thin and do not validate `regno`; behavior for CR/PSW/accumulator access still depends on handler macros invoked by `GET_H_CR`, `SET_H_CR`, `GET_H_ACCUM`, etc.
- Study notes: unlike plain `h_pc`/`h_gr`, some state is intentionally mediated through handler macros, so these functions are not all equivalent direct loads/stores.

## `sources/binutils-gdb/sim/m32r/cpu2.h`
- Purpose: generated CPU-family header for `m32r2f`, extending the base M32R model with parallel-execution and extra accumulator support.
- Important symbols/config: `MAX_PARALLEL_INSNS 2` enables dual-issue modeling. `M32R2F_CPU_DATA` adds `h_accums[2]` beyond the single `h_accum`. `struct parexec` stores queued writeback values for many instruction formats.
- Dependencies: `cgen-engine.h` plus the same CGEN simulator types as `cpu.h`; it is tightly paired with `decode2.c`/semantic code through `union sem_fields`, `argbuf`, extraction macros, and the larger `M32R2F_INSN_TYPE` space.
- Integration role: defines the operand-carrier format for decode and the deferred-result carrier for parallel execution. `struct parexec` is the key extra contract for writeback sequencing in dual-issue mode.
- Risks: much larger surface area than `cpu.h`, with many duplicated format structs and specialized queued outputs. Manual reasoning is harder because semantic inputs (`argbuf.fields`) and queued outputs (`parexec.operands`) are separate representations.
- Study notes: the family-specific additions cluster around accumulator instructions, conditional control flow (`jc`), saturating ops, and store-plus variants. Comparing `union sem_fields` and `struct parexec` shows which instructions can be deferred/written back separately.

## `sources/binutils-gdb/sim/m32r/cpuall.h`
- Purpose: umbrella include that selects the generated CPU/decode/engine headers for each M32R simulator family.
- Important symbols/config: conditional inclusion on `WANT_CPU_M32RBF`, `WANT_CPU_M32RXF`, `WANT_CPU_M32R2F`; exported machine descriptors `m32r_mach`, `m32rx_mach`, `m32r2_mach`.
- Dependencies: family-specific `eng*.h`, `cpu*.h`, `decode*.h`. When no `WANT_CPU` is defined, it provides minimal generic `argbuf` and `scache` definitions.
- Integration role: central dispatch header letting shared code compile either against a concrete family or against a family-agnostic placeholder layout.
- Risks: build behavior depends heavily on preprocessor state; incorrect `WANT_CPU_*` defines will pull in the wrong family ABI or leave only the stripped generic fallback types.
- Study notes: this file is the easiest way to see the supported M32R simulator variants and how the generated headers are partitioned.

## `sources/binutils-gdb/sim/m32r/cpux.c`
- Purpose: generated accessor wrappers for `m32rxf` CPU state, structurally parallel to `cpu2.c`.
- Important symbols: `m32rxf_h_*_get/set` for PC, GRs, CRs, `h_accum`, `h_accums[2]`, condition bit, PSW, backup PSWs, and lock.
- Dependencies: `sim-main.h`, `cgen-ops.h`, and the `WANT_CPU m32rxf` family selection defines.
- Integration role: provides the callable register/state API promised by `cpux.h` while preserving handler-mediated access for CR/PSW/accumulator fields.
- Risks: same generated thin-wrapper risks as `cpu2.c`: no visible register-number validation and hidden semantics inside handler macros.
- Study notes: this file is almost a family rename of `cpu2.c`; meaningful behavior differences live in the headers and semantics, not here.

## `sources/binutils-gdb/sim/m32r/cpux.h`
- Purpose: generated CPU-family header for `m32rxf`, broadly similar to `m32r2f` but without the extra `parexec` block shown in `cpu2.h`.
- Important symbols/config: `MAX_PARALLEL_INSNS 2`; `M32RXF_CPU_DATA` includes `h_accums[2]`; handler-based access is used for CR, PSW, and accumulators.
- Dependencies: `cgen-engine.h` and the surrounding CGEN simulator types/macros; decode/semantic coupling happens through `union sem_fields`, `argbuf`, and extraction macros.
- Integration role: defines the execution ABI for the `m32rxf` decoder/semantics, including operand storage for accumulator-aware instructions like `rac_dsi`, `machi_a`, `mvfachi_a`, `mvtachi_a`.
- Risks: macro-heavy generated code, repeated format layouts, and unchecked register indexing again make manual modification error-prone.
- Study notes: compared with `cpu2.h`, this header has the same main state additions (`h_accums[2]`) but lacks the visible queued-output `parexec` struct in the provided text, suggesting different organization of parallel-exec support across families/files.

## `sources/binutils-gdb/sim/m32r/decode.c`
- Purpose: generated instruction decoder for `m32rbf`; it maps instruction bit patterns to `M32RBF_INSN_TYPE` entries and fills `ARGBUF` fields for semantic execution.
- Important symbols/config: static `m32rbf_insn_data[M32RBF_INSN__MAX]`, `m32rbf_insn_sem[]`, `m32rbf_insn_sem_invalid`, `m32rbf_init_idesc_table`, and `m32rbf_decode`. `init_idesc` binds enum entries to CGEN instruction metadata and optional timing.
- Dependencies: `sim-main.h`, `sim-assert.h`, `cgen-mem.h`, `cgen-ops.h`, plus `CPU_CPU_DESC`, `CGEN_CPU_INSN_TABLE`, `CGEN_TRACE_EXTRACT`, and profiling macros from the CGEN framework.
- Integration role: this is the family’s front-end execution step. It classifies the opcode with nested switch/mask logic, selects an `IDESC`, records operand pointers/immediates in `abuf->fields`, and optionally records profiling register-use metadata.
- Notable visible behavior: decoding is table-driven only after a generated switch tree chooses an enum; field extraction stores direct pointers into `CPU(h_gr)` for many operands, so semantics operate on live register storage. Branch immediates are precomputed as PC-relative targets, not raw offsets.
- Risks: dense bit-mask logic is hard to audit manually; many semantic formats reuse unrelated storage structs via `#define FLD(...)`, so a generation bug would be subtle. Invalid decoding falls back to `M32RBF_INSN_X_INVALID` rather than hard-failing here.
- Study notes: the visible decoder covers classic integer, branch, load/store, trap, PSW, lock, and accumulator moves. `m32rbf_insn_sem[]` is a good catalog of supported instructions for this family.

## `sources/binutils-gdb/sim/m32r/decode.h`
- Purpose: public decode interface and enum definitions for `m32rbf`.
- Important symbols: `m32rbf_decode`, `m32rbf_init_idesc_table`, semantic-table init hooks, `M32RBF_INSN_TYPE`, `M32RBF_SFMT_TYPE`, and function-unit/profiling handler declarations.
- Dependencies: relies on types like `SIM_CPU`, `IADDR`, `CGEN_INSN_WORD`, `ARGBUF`, and `IDESC` coming from included simulator headers elsewhere.
- Integration role: this header is the stable contract between generated decode code and user-written model/semantic code. The enum values index `IDESC` tables and profiling/timing arrays.
- Risks: enum ordering is ABI-relevant within the generated simulator; any mismatch against generated tables or model timing arrays would break decode/execute correspondence.
- Study notes: the function-unit declarations show the visible execution-model categories for this family: `store`, `load`, `cti`, `mac`, `cmp`, and generic `exec`, plus a `test` model.

## `sources/binutils-gdb/sim/m32r/decode2.c`
- Purpose: generated instruction decoder for `m32r2f`, extended for dual-issue/parallel execution and a larger ISA.
- Important symbols/config: `NOPAR (-1)` sentinel, `m32r2f_insn_sem[]` entries carrying `type`, `index`, `sfmt`, `par_index`, and `write_index`, and `m32r2f_init_idesc_table` wiring `par_idesc` chains from normal decode to parallel form to writeback form.
- Dependencies: same CGEN simulator stack as `decode.c`; additionally depends on `IDESC.par_idesc` existing and on the much larger enum space from `decode2.h`.
- Integration role: beyond ordinary decode, this file builds the scheduling metadata for parallel execution. For instructions that can dual-issue, the normal instruction descriptor links to a `PAR_*` descriptor, which links again to a `WRITE_*` descriptor.
- Notable visible behavior: ISA coverage is broader than `m32rbf`, adding `jc/jnc`, `bcl/bncl`, saturating arithmetic, compare-equal/compare-zero, byte/halfword divide/remainder variants, store-plus byte/halfword forms, `sc/snc`, and multi-accumulator instructions.
- Risks: the `init_idesc_table` dual `if (t->par_index != NOPAR)` blocks assume `write_index` is valid whenever `par_index` is; generation errors here would corrupt the IDESC chain. As in `decode.c`, raw register pointer capture and heavy field-struct reuse make debugging subtle.
- Study notes: this file is the clearest evidence that `m32r2f` models split-phase execution. The `insn_sem` table is more than an opcode catalog; it is also the parallel scheduling map.

## `sources/binutils-gdb/sim/m32r/decode2.h`
- Purpose: public decode and execution-model interface for `m32r2f`.
- Important symbols: `m32r2f_decode`, `m32r2f_init_idesc_table`, semantic init hooks, large `M32R2F_INSN_TYPE` enum including ordinary, `PAR_*`, and `WRITE_*` pseudo-instructions, and `M32R2F_SFMT_TYPE`.
- Dependencies: same simulator core types as `decode.h`; function-unit hooks are family/model-specific (`m32r2f_model_m32r2_*`).
- Integration role: defines the enum namespace used by `decode2.c`’s descriptor table and by the model timing/profiling infrastructure. The appended `PAR_*` and `WRITE_*` values are central to the dual-issue writeback pipeline.
- Risks: the enum is very large and structurally significant; accidental reordering or partial regeneration would invalidate the descriptor and timing table layout.
- Study notes: compared with `decode.h`, this header shows the architectural jump from single-path decode to staged parallel execution. The function-unit set remains similar, but the instruction enum now explicitly includes internal scheduling artifacts.
