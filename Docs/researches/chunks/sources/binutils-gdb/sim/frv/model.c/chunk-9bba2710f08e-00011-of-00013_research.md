## `sources/binutils-gdb/sim/frv/model.c` (chunk)

- **Purpose:** This chunk is the FR-V simulator’s “simple” instruction timing/model layer. It defines a very large set of `model_simple_*` handlers, each returning cycle cost for one decoded instruction, and starts the `frv_timing[]` table that maps `FRVBF_INSN_*` opcodes to model callbacks plus execution-unit timing metadata.

- **Important symbols/configuration:**
  - `model_simple_*` functions all share the same shape:
    - recover decoded operands via `const ARGBUF *abuf = SEM_ARGBUF((SEM_ARG) sem_arg);`
    - grab descriptor `const IDESC *idesc = abuf->idesc;`
    - initialize `referenced = 0`
    - call `frvbf_model_simple_u_exec(current_cpu, idesc, 0, referenced)`
    - return accumulated `cycles`
  - `FLD(f)` is repeatedly rebound to a format-specific decoded field struct, e.g. `abuf->fields.sfmt_cstbfu.f`, `sfmt_bceqlr`, `sfmt_cfmadds`, `sfmt_cmqmachs`.
    - In this chunk the macro is usually unused except to lock each wrapper to the correct decode format.
  - `abuf->written` is copied to `insn_referenced` but marked `UNUSED` in these wrappers, suggesting richer models may consume register-write dependency info even though the simple model does not.
  - `frv_timing[]` entries have the form:
    - `{ FRVBF_INSN_..., model_frv_..., { { (int) UNIT_FRV_U_EXEC, 1, 1 } } }`
    - visible timing metadata is almost uniformly one `UNIT_FRV_U_EXEC` slot with latency/issue values `1, 1`.
  - The table covers many instruction classes visible here: stores, conditional loads/stores, branches, traps, cache/TLB ops, FP moves/conversions/arithmetic, media/SIMD-ish ops, accumulator ops.

- **Dependencies:**
  - Core simulator types/macros: `SIM_CPU`, `CPU`, `ARGBUF`, `IDESC`, `SEM_ARG`, `SEM_ARGBUF`, `UNUSED`.
  - Decode-format-specific field unions under `abuf->fields.sfmt_*`.
  - Timing/model helpers: `frvbf_model_simple_u_exec`.
  - Instruction identity/configuration: `FRVBF_INSN_*` enum values, `INSN_TIMING`, `UNIT_FRV_U_EXEC`.
  - The `frv_timing[]` table depends on a parallel set of `model_frv_*` callbacks, which are referenced here but mostly defined outside this visible chunk.

- **Integration role:**
  - These wrappers are the glue between decoded instruction arguments and the simulator’s generic simple execution-unit timing routine.
  - `frv_timing[]` is the dispatch/config table the simulator can use to look up per-opcode timing behavior and execution-unit occupancy.
  - The repetitive one-call wrappers imply this file supports multiple model granularities: the “simple” model collapses many instructions onto identical `U_EXEC` timing, while other `model_frv_*` functions likely provide specialized behavior where needed.

- **Risks / maintenance concerns:**
  - Extremely high repetition makes copy/paste or generator-template mistakes hard to spot. The main failure mode is pairing an opcode/function name with the wrong `sfmt_*` decode layout.
  - Because most wrappers ignore decoded fields and dependency info, the simple model likely under-models hazards, memory effects, or variable-latency behavior.
  - `frv_timing[]` is tightly coupled to opcode enums and callback names; enum drift or missing table entries would silently break timing dispatch.
  - The comment about assuming `UNIT_NONE == 0` indicates termination/encoding conventions matter; changing unit enum layout would be risky.

- **Study notes:**
  - Treat `model_simple_*` as mostly generated boilerplate and focus review effort on places where the decode format changes, because that is where mismatches are most likely.
  - The more interesting artifact in this chunk is `frv_timing[]`: it shows which instructions get dedicated `model_frv_*` handlers versus generic simple wrappers and reveals the simulator’s timing abstraction (`unit`, issue count, latency).
  - Useful slices to compare later:
    - one plain store/load family (`st*`, `ld*`)
    - one branch family (`b*`, `fb*`, `*lr`)
    - one FP family (`fadd*`, `fcmp*`, `fmadd*`)
    - one media/accumulator family (`m*`, `mq*`, `cm*`)
  - This chunk starts mid-function and ends mid-table, so any conclusions about completeness or default fallbacks should be treated as local to the visible region only.
