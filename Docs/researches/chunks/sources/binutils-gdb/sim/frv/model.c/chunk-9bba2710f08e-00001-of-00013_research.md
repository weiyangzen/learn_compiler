## `sources/binutils-gdb/sim/frv/model.c`

Partial view only. This chunk is a machine-generated FR-V simulator profiling/model file guarded by `#if WITH_PROFILE_MODEL_P`. Its visible role is to provide one per-instruction model hook, almost all of which translate a decoded instruction into a cycle estimate by calling the common backend `frvbf_model_frv_u_exec(current_cpu, idesc, 0, referenced)`.

Important symbols and configuration:
- `WANT_CPU frvbf` / `WANT_CPU_FRVBF` select the FR-V BF simulator target before including `sim-main.h`.
- Every handler has signature `static int model_frv_* (SIM_CPU *current_cpu, void *sem_arg)`.
- Common decode/plumbing types and macros are `SIM_CPU`, `ARGBUF`, `IDESC`, `SEM_ARGBUF`, `SEM_ARG`, and `UNUSED`.
- Each function defines `FLD(f)` against one `abuf->fields.sfmt_*` layout, e.g. `sfmt_addcc`, `sfmt_cswap`, `sfmt_cfmadds`, `sfmt_fcbeqlr`. In this chunk those macros are not otherwise used; they primarily bind the handler to the expected decode format.
- `abuf->written` is copied into local `insn_referenced`, but in the visible code it is unused except to suppress warnings.

Dependencies and integration role:
- Depends on `sim-main.h` for simulator core types/macros and on CGEN-generated decode structures embedded in `ARGBUF`.
- Depends heavily on the shared modeling routine `frvbf_model_frv_u_exec`, which appears to own the real timing logic; these wrappers mostly classify the instruction and forward the `IDESC`.
- The visible handlers cover a broad cross-section of the ISA: integer ALU, shifts, multiply/divide, immediate forms, loads/stores, conditional/cancelled variants, branches/calls/jumps, traps, cache/TLB/system ops, control-register logic, and floating-point arithmetic/conversion/compare/fused ops. This suggests the file is a dispatch layer between semantic decode and the profiling model.

Risks and maintenance notes:
- Because the file is generated, manual edits are likely to be overwritten; fixes should probably happen in the generator/CGEN description, not here.
- The visible implementation is highly repetitive and thin. If timing differences are needed for specific opcodes, they are probably hidden in `frvbf_model_frv_u_exec` or generator metadata rather than in these wrappers.
- The repeated `referenced = 0` / `abuf->written` pattern hints at profiling hooks that may be incomplete or intentionally stubbed in this target; worth checking whether reference tracking is implemented elsewhere.
- Since this is only a chunk, registration tables or opcode-to-handler mapping are not visible here; study should continue where these `model_frv_*` functions are installed or invoked.

Study notes:
- Treat function names as the ISA inventory for the FR-V profiling model.
- Group handlers by `sfmt_*` decode format to understand operand families faster than reading them one by one.
- The most useful next step is to inspect `frvbf_model_frv_u_exec` and the tables that bind opcodes to these handlers, because that is where opcode-specific timing behavior is likely to live.
