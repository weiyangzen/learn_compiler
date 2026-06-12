# Research: sources/gcc/gcc/stack-ptr-mod.cc

## Purpose
Implements an RTL pass that determines whether the stack pointer remains constant throughout a function before prologue/epilogue emission.

## Important APIs/Data Structures
- `notice_stack_pointer_modification_1` is the callback passed to `note_stores`.
- `pass_stack_ptr_mod` is the RTL pass class, created by `make_pass_stack_ptr_mod`.
- The pass updates `crtl->sp_is_unchanging` and may call `df_update_exit_block_uses`.

## Control Flow
The callback marks the function as stack-pointer-changing if it sees either a direct store to `stack_pointer_rtx` or an autoincrement/autodecrement memory access rooted at the stack pointer. The pass initializes `crtl->sp_is_unchanging` from `fun->calls_alloca`; if still plausible, it scans every instruction of every basic block and stops early on the first modifying instruction. If the result flips to true in a context with dataflow info, it refreshes exit block uses.

## Dependencies
Depends on RTL and dataflow infrastructure from `rtl.h`, `df.h`, `emit-rtl.h`, `backend.h`, and pass infrastructure from `tree-pass.h`.

## Integration Points
Targets can consult `crtl->sp_is_unchanging` to emit simpler epilogues. The pass therefore sits in the backend pipeline as a small property discovery step that feeds later frame/epilogue logic.

## Risks
The analysis is intentionally narrow and only useful before epilogues are emitted. Its correctness hinges on `note_stores` exposing all relevant stack-pointer effects, including the special handling for push-like autoinc memory forms. Missing a target-specific pattern here could pessimize or misinform backend decisions.

## Test/Build Signals
There are no local selftests. The file’s practical signal is backend correctness: targets depending on `sp_is_unchanging` will exercise this pass during normal compilation.
