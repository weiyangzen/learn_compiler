## `sources/binutils-gdb/sim/frv/sem.c`

Machine-generated CGEN semantic implementation for the `frvbf` simulator target. This visible chunk defines many `static SEM_PC` instruction handlers via `SEM_FN_NAME(frvbf, ...)`, covering arithmetic/logic, condition-code updates, loads/stores, register moves, swaps, and a large set of integer/floating branch forms. The file is clearly dispatch-facing simulator code rather than hand-maintained logic.

Important configuration and symbols:
- `WANT_CPU frvbf` / `WANT_CPU_FRVBF` select the target CPU model.
- `FAST_P` switches naming (`_semf_` vs `_sem_`) and disables `CGEN_TRACE_RESULT` in fast builds.
- `GET_ATTR`, `SEM_NEXT_VPC`, `SEM_ARGBUF`, `ARGBUF`, and `FLD(...)` macros tie handlers to decoded instruction fields and next-PC calculation.
- Most state mutation is deferred through `sim_queue_*` helpers (`sim_queue_fn_si_write`, `sim_queue_qi_write`, `sim_queue_pc_write`, etc.), suggesting ordered commit/hazard modeling instead of immediate writes.
- `abuf->written` bitmasks are populated for many conditional/update forms, so downstream scheduling/scache logic can know which outputs were actually produced.
- Special scache/PBB hooks appear in `x_before`, `x_after`, `x_begin`, `x_chain`, `x_cti_chain` under `WITH_SCACHE_PBB_FRVBF`.

Dependencies visible in this chunk:
- Includes: `sim-main.h`, `cgen-mem.h`, `cgen-ops.h`.
- Heavy use of helper APIs/macros not defined here: register accessors (`GET_H_GR`, `GET_H_FR_INT`, `GET_H_SPR`, `CPU(h_iccr[..])`, `CPU(h_fccr[..])`), memory helpers (`frvbf_read_mem_*`, `frvbf_write_mem_*`), branch modeling (`frvbf_model_branch`), exception-aware loads (`frvbf_check_non_excepting_load`), arithmetic helpers (`frvbf_signed_integer_divide`, `frvbf_shift_left_arith_saturate`, `frvbf_iacc_cut`, `frvbf_set_icc_for_shift_*`), and quad-load/store helpers.

Integration role:
- This file is the instruction-semantics layer between decode and simulator state updates.
- Handlers read decoded operands from `abuf->fields.sfmt_*`, compute results with CGEN ops (`ADDSI`, `SUBSI`, `MULDI`, etc.), and queue architectural state changes.
- Control-flow instructions model prediction/branch behavior with `frvbf_model_branch` before optionally queueing PC writes.
- Memory forms encode architectural variants directly: plain, conditional (`c*`), non-excepting (`n*`), update/autoincrement (`*u`), immediate-offset (`*i`), and double/quad register forms.

Notable patterns in the visible code:
- Arithmetic/logical base ops (`add`, `sub`, `and`, `or`, `xor`, shifts) have direct register-to-register and immediate families.
- `*cc` and `*xcc` forms explicitly manipulate integer condition-code bits in `h_iccr`; floating and branch conditions read from `h_fccr`/`h_cccr`.
- Saturating and accumulator ops (`smass`, `smsss`, `addss`, `subss`, `slass`, `scutss`) embed overflow handling inline or delegate to helpers.
- Loads/stores cover GR, FR integer views, CPR, double/quad transfers, and swap instructions; some guard writes when destination register index is zero.
- Update-address forms call `frvbf_force_update(current_cpu)` after queueing base-register changes, indicating ordering/visibility requirements.
- Link-register branch families use SPR indices `272` and `273` directly in this chunk, with countdown-style conditional behavior in `bctrlr`/`bcralr`/related forms.

Risks and maintenance concerns:
- Because this is generated and extremely repetitive, correctness depends more on the CGEN spec/generator than on this C file; manual edits would be fragile.
- `abuf->written` bit positions vary by format and instruction family, so any consumer bug or generator mismatch could cause subtle scheduling/state visibility errors.
- Auto-update memory forms have alias-sensitive behavior (`if (NESI(f_GRi, f_GRk))`) that must stay consistent with architecture rules.
- Branch conditions are encoded through manual bit tests on `iccr`/`fccr`; these are easy to misread during debugging and should be traced back to flag layout definitions.
- Non-excepting loads delegate almost all safety semantics to `frvbf_check_non_excepting_load`; this file alone is insufficient to verify fault behavior.

Study notes:
- Read this by instruction family, not function-by-function; the generator emits templates with small operand/flag variations.
- Track `sfmt_*` structs to understand operand encoding groups.
- For real behavior questions, cross-reference the delegated helpers: divide, memory access, quad transfers, branch modeling, ICC update helpers, and scache hooks.
- Since this is only chunk `00001-of-00004`, visible coverage ends mid-handler (`bclelr`), so later instruction classes are not available from this prompt.
