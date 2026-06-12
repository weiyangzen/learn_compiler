# Research: sources/gcc/gcc/config/bfin/bfin-protos.h

## Purpose
`bfin-protos.h` declares Blackfin backend entry points that cannot live in `bfin.h` because of dependency complications. It also centralizes anomaly-workaround bit definitions used across the backend and machine description.

## Important APIs/Data Structures
- Workaround bit masks and predicates:
  - `WA_SPECULATIVE_LOADS`, `WA_SPECULATIVE_SYNCS`, `WA_RETS`, `WA_INDIRECT_CALLS`
  - `WA_05000257`, `WA_05000283`, `WA_05000315`, `WA_LOAD_LCREGS`, `WA_05000074`
  - corresponding `ENABLE_WA_*` macros
- Function declarations spanning argument handling, addressing, builtin-related expansion, move splitting, prologue/epilogue expansion, cpymem expansion, trampoline support, and hardware loops.
- Representative declarations: `init_cumulative_args`, `bfin_expand_call`, `expand_move`, `bfin_expand_prologue`, `bfin_expand_epilogue`, `bfin_hardware_loop`, `function_arg_regno_p`.

## Control Flow
- This file does not implement behavior, but it enables cross-file and machine-description references to backend functions.
- The workaround macros turn a global `bfin_workarounds` bitset into readable predicates used by control-flow-sensitive code.

## Dependencies
- Depends on shared backend globals such as `bfin_workarounds`.
- Declared functions are largely implemented in [`bfin.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/bfin/bfin.cc).

## Integration Points
- Bridges C++ backend implementation and the Blackfin machine description / headers.
- The anomaly macros directly support speculation, return-sequence, and loop-register workaround logic in `bfin.cc`.
- Consumers can include this header without pulling the heavier dependency set that would come from full backend implementation headers.

## Risks
- Macro predicates encode silicon-anomaly policy and one special condition for indirect calls (`!TARGET_ICPLB`); changing them changes codegen safety properties.
- Prototype drift between this header and `bfin.cc` would produce build failures or, worse, subtle ABI mismatches in C++ if signatures changed carelessly.

## Test/Build Signals
- Build signal: header consistency with `bfin.cc` is the main immediate check.
- Indirect validation comes from tests covering speculative-load workarounds, interrupt prologues, calling convention, and cpymem expansion.
