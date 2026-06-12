# Research: sources/gcc/gcc/resource.cc

## Purpose
`resource.cc` computes which machine resources an RTL instruction references, sets, or requires to remain live at control-flow targets. It exists primarily to support delay-slot scheduling and post-RA reorganization, where GCC needs conservative hazard information even after the CFG and classic dataflow facts have become partially stale.

## Important APIs/Data Structures
- `struct target_info`: per-target cache entry keyed by `INSN_UID`, storing reconstructed live hard registers, the source basic block index, and a generation tick.
- `struct resources` from `resource.h`: bitset-style description of memory, volatility, condition-code use, and hard-register use.
- `mark_referenced_resources(rtx, resources *, bool)`: recursively marks resources read by an RTL expression or instruction.
- `mark_set_resources(rtx, resources *, int, enum mark_resource_type)`: recursively marks resources written or clobbered by an RTL expression or instruction.
- `mark_target_live_regs(rtx_insn *insns, rtx target_maybe_return, resources *)`: reconstructs hard-register liveness at a target instruction or function end.
- `init_resource_info(rtx_insn *epilogue_insn)` / `free_resource_info()`: lifecycle hooks for caches and end-of-function resource baselines.
- `clear_hashed_info_for_insn`, `clear_hashed_info_until_next_barrier`, `incr_ticks_for_insn`: invalidation/update hooks for reorg when code motion changes local facts.
- `mark_end_of_function_resources(rtx trial, bool include_delayed_effects)`: extends the modeled end-of-function requirements.
- File-level state includes `start_of_epilogue_needs`, `end_of_function_needs`, `target_hash_table`, `bb_ticks`, `current_live_regs`, and `pending_dead_regs`.

## Control Flow
The file has two main modes: recursive resource classification and target liveness reconstruction.

`mark_referenced_resources` walks RTL trees by opcode. It special-cases key nodes:
- `REG` and `SUBREG` add hard-register uses.
- `MEM` marks memory/volatile access and recurses into the address.
- `SET` treats the source as read, but also accounts for destination-side addressing or partial-write forms.
- `CALL_INSN` optionally includes delayed effects such as stack/frame/global register usage and call argument `USE`s that were not moved into delay slots.
- Generic cases recurse over `e` and `E` operands using `GET_RTX_FORMAT`.

`mark_set_resources` performs the analogous write-side walk. It handles:
- call-clobbered registers, memory, and CC state for `CALL_INSN` when `MARK_SRC_DEST_CALL` is requested
- `SET`, `CLOBBER`, `SEQUENCE`, auto-inc/auto-dec forms, extracts, and destination-side `MEM`/`REG`/`SUBREG`
- delayed-set suppression when `INSN_SETS_ARE_DELAYED`

`mark_target_live_regs` is the higher-level algorithm used by delay-slot filling. It first handles special cases like returns and function end. Otherwise it:
1. Looks up or allocates a `target_info` cache entry.
2. Finds a nearby basic block start using `find_basic_block`, searching backward toward a `BARRIER` because normal CFG ownership may no longer be trustworthy.
3. Seeds `current_live_regs` from `DF_LR_IN` and artificial defs at the block boundary.
4. Scans instruction-by-instruction from the block start to the target, skipping annulled target-path delay-slot insns via `next_insn_no_annul`.
5. Applies call clobbers, `REG_DEAD`, `REG_UNUSED`, `note_stores`, label boundaries, and `NOTE_INSN_EPILOGUE_BEG` to incrementally reconstruct the live set.
6. Stores the result in the hash table if caching is enabled.

`init_resource_info` precomputes `end_of_function_needs` and `start_of_epilogue_needs`, allocates the hash table and `bb_ticks`, and temporarily annotates block-start labels with `BLOCK_FOR_INSN`. `free_resource_info` reverses those allocations and annotations.

## Dependencies
- Depends on GCC RTL, DF, ABI, and register headers: `rtl.h`, `df.h`, `regs.h`, `emit-rtl.h`, `insn-attr.h`, `function-abi.h`.
- Uses ABI information via `insn_callee_abi(call_insn).full_reg_clobbers()`.
- Uses dataflow facts via `DF_LR_IN`, `FOR_EACH_ARTIFICIAL_DEF`, and `df_epilogue_uses_p`.
- Consumes target/platform state such as `frame_pointer_needed`, `EXIT_IGNORE_STACK`, `targetm.flags_regnum`, and global register tables.
- Is directly coupled to delay-slot scheduling in `reorg.cc`, which initializes, queries, invalidates, and frees this module.

## Integration Points
- The exported interface in `resource.h` is used by late RTL passes to reason about read/write hazards and live-out registers.
- `mark_target_live_regs` is specifically designed to work after code motion has invalidated pristine CFG assumptions, making it a bridge between DF analysis and reorganization.
- End-of-function resource modeling interacts with epilogue generation, return-value registers, and shrink-wrapped/prologue-epilogue behavior.
- Cache invalidation entry points are intended for callers that move or delete instructions while keeping the same function-level analysis context alive.

## Risks
- The logic is conservative by design, but if it becomes insufficiently conservative around `CALL_INSN`, annulled branches, or labels, delay-slot scheduling can mis-handle hard-register liveness and miscompile.
- The module depends on a mixture of stale CFG structure and fresh local scanning. If `find_basic_block` cannot find a trustworthy anchor, it falls back to "everything live", which is safe but can pessimize scheduling.
- Temporary use of `BLOCK_FOR_INSN` on labels is stateful; callers must pair `init_resource_info` and `free_resource_info`.
- Hard-register-only assumptions in several paths (`gcc_assert(last_regno <= FIRST_PSEUDO_REGISTER)`) mean misuse on pseudo-register contexts would fail loudly.

## Test/Build Signals
- The file exposes a stable C-style interface declared in `resource.h`, indicating it is a shared backend utility rather than a pass on its own.
- Safety checks rely on `gcc_assert` for hard-register assumptions and sequence shapes.
- Build-time integration is implicit through inclusion by `reorg.cc` and other late RTL utilities.
- There are no selftests here; useful validation signals are successful delayed-branch scheduling, stable dump output, and absence of liveness-related assertions during backend execution.
