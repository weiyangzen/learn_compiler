# Research: sources/gcc/gcc/regstat.cc

## Purpose
`regstat.cc` computes and owns several per-register summary tables used by GCC RTL passes: counts of sets and references, estimated frequency/death/basic-block usage information, counts of calls crossed by live ranges, and the special set of pseudos live across `setjmp`. It is a lightweight statistics layer built on top of GCC's DF framework.

## Important APIs/data structures
- Global storage:
  - `regstat_n_sets_and_refs`: array of `regstat_n_sets_and_refs_t` records backing `REG_N_SETS` and `REG_N_REFS`.
  - `reg_info_p`: array of `reg_info_t` records backing `REG_FREQ`, `REG_N_DEATHS`, `REG_N_CALLS_CROSSED`, and `REG_BASIC_BLOCK`.
  - `reg_info_p_size`: current allocated length of `reg_info_p`.
  - `setjmp_crosses`: bitmap of pseudos that must not be placed in hard registers because they are live across a `setjmp`.
- Public APIs:
  - `regstat_init_n_sets_and_refs()`
  - `regstat_free_n_sets_and_refs()`
  - `regstat_compute_ri()`
  - `regstat_free_ri()`
  - `regstat_get_setjmp_crosses()`
  - `regstat_compute_calls_crossed()`
  - `regstat_free_calls_crossed()`
  - `dump_reg_info(FILE *)`
- Internal helpers:
  - `regstat_bb_compute_ri(basic_block, bitmap)`
  - `regstat_bb_compute_calls_crossed(unsigned int, bitmap)`

## Control flow
- `regstat_init_n_sets_and_refs()`
  - Pushes `TV_REG_STATS`, grows DF register info, allocates the `regstat_n_sets_and_refs` array, then copies per-register def/use counts from DF.
  - If debug bind insns can exist, it walks each register's use chain and subtracts uses that come from debug insns so `REG_N_REFS` reflects optimization-relevant uses only.
- `regstat_free_n_sets_and_refs()` frees that array and nulls the global pointer.
- `regstat_compute_ri()` computes the full `reg_info_p` table.
  - It allocates a scratch `live` bitmap and the `setjmp_crosses` bitmap.
  - It sizes `max_regno` and `reg_info_p` from `max_reg_num()`.
  - It iterates all basic blocks and delegates to `regstat_bb_compute_ri()`.
  - After all blocks, it revisits `setjmp_crosses` pseudos and forces their `REG_BASIC_BLOCK` to `REG_BLOCK_UNKNOWN`, reflecting the special placement hazard.
- `regstat_bb_compute_ri()` performs a reverse walk over one basic block.
  - Seeds `live` from `df_get_live_out(bb)`.
  - Marks regs live at block exit as global.
  - Processes artificial defs/uses at the block bottom.
  - Scans non-debug insns in reverse:
    - counts `REG_DEAD` notes into `REG_N_DEATHS`;
    - for calls, increments `REG_N_CALLS_CROSSED` for every currently live register and records `setjmp_crosses` if the call carries `REG_SETJMP`;
    - for real defs, clears liveness unless the def is partial or conditional, and updates pseudo frequency/basic-block residency;
    - for uses, updates pseudo frequency/basic-block residency.
- `regstat_compute_calls_crossed()` is a cheaper alternative that allocates `reg_info_p` and fills only the `calls_crossed` field by running `regstat_bb_compute_calls_crossed()` over each block.
- `regstat_bb_compute_calls_crossed()` mirrors the reverse liveness walk but only updates the live set and increments `REG_N_CALLS_CROSSED` at calls.
- `dump_reg_info()` prints per-pseudo diagnostics using either `regstat_n_sets_and_refs` or DF counts, plus block locality, deaths, calls crossed, pseudo size, preferred/alternate classes, and pointer-ness.

## Dependencies
- Core dependencies are GCC DF and RTL layers: `df.h`, `rtl.h`, `backend.h`, and CFG/basic-block iterators.
- Uses the register interfaces declared in `regs.h`, including access macros and pseudo-size helpers.
- Depends on timevar instrumentation (`TV_REG_STATS`) and current-function state (`cfun`, `reload_completed`).
- Consumes register class queries such as `reg_preferred_class()` and `reg_alternate_class()` for dumping.

## Integration points
- Supplies the backing storage for the macros in `regs.h`, making it a shared service for register allocation, scheduling, and optimization passes.
- `regrename.cc` relies on related register metadata from `regs.h`, although it does not directly call the heavy `regstat_*` builders in this file.
- `sched_deps` is called out in comments as a consumer of `regstat_compute_calls_crossed()`.
- The `setjmp_crosses` bitmap is a policy hook for any pass that must avoid placing vulnerable pseudos in hard registers.
- `dump_reg_info()` integrates with GCC dump files and is the human-readable observability path for these summaries.

## Risks
- The code is only as accurate as the DF state it snapshots. Passes that mutate RTL without maintaining DF must rebuild or avoid these summaries.
- `REG_N_REFS` intentionally excludes debug-only uses, which is correct for optimization heuristics but can surprise code expecting raw use counts.
- Partial and conditional defs are treated conservatively in liveness, which can overapproximate live ranges.
- `setjmp` handling is subtle: the file deliberately treats pseudos live across `setjmp` as unsafe for hard-register allocation even when they appear dead at some points.
- `reg_info_p` is reused for both the full RI computation and the calls-crossed-only computation; callers must pair the right compute/free functions and understand which fields are meaningful.

## Test/build signals
- Build signal is successful linkage against DF iterators/macros and the `regs.h` globals this file defines.
- Runtime signal includes valid dump output from `dump_reg_info()` and stable behavior of passes that consult `REG_N_REFS`, `REG_FREQ`, or `REG_N_CALLS_CROSSED`.
- The functions contain assertions guarding lifecycle misuse, such as double allocation or freeing uninitialized global arrays.
- Reverse-block scans over DF data are sensitive to RTL/DF consistency, so regressions typically show up as wrong heuristics, failed assertions, or miscompiles in register-sensitive tests.
