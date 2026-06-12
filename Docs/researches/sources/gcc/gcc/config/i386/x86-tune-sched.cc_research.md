# Research: sources/gcc/gcc/config/i386/x86-tune-sched.cc

## Purpose
This file implements x86 scheduler hooks that turn generic GCC dependence edges into microarchitecture-specific latency and fusion decisions. It is the behavioral side of x86 tuning, complementing the declarative flags in `x86-tune.def`.

## Important APIs/Data Structures
- `ix86_issue_rate()` maps `ix86_tune` processor ids to maximum per-cycle issue width.
- `ix86_agi_dependent()` detects address-generation interlock cases by examining memory operands in `recog_data`.
- `ix86_adjust_cost()` is the main latency-adjustment hook; it inspects `enum attr_type`, `enum attr_memory`, RTL sets, and current CPU tuning.
- `ia32_multipass_dfa_lookahead()` feeds Haifa scheduler lookahead.
- `ix86_macro_fusion_p()` and `ix86_macro_fusion_pair_p()` decide whether compare/test/ALU plus branch pairs may fuse.
- Key RTL structures are `rtx_insn`, `rtx`, `single_set`, `PATTERN`, and decomposed addresses via `ix86_address`.

## Control Flow
`ix86_issue_rate()` is a pure switch over `ix86_tune`. `ix86_adjust_cost()` exits early for anti/output dependencies, rejects unrecognized insns, then runs a processor-specific switch that tweaks cost for AGI hazards, push/pop stack-engine behavior, integer-to-FP conversion, store-forwarding, and load overlap. Macro-fusion logic first validates jump/flags dependencies, then classifies compare/test/ALU patterns, memory/immediate forms, and RIP-relative addressing before returning a boolean fusion decision.

## Dependencies
The file depends on GCC backend internals from `rtl.h`, `backend.h`, `target.h`, `insn-attr.h`, `recog.h`, and `tm_p.h`. It also relies on generated instruction attributes such as `get_attr_type`, `get_attr_memory`, `get_attr_unit`, and target feature macros like `TARGET_FUSE_ALU_AND_BRANCH_MEM`.

## Integration Points
These hooks are called by GCC's scheduler and instruction combiner pipeline after RTL recognition. The processor ids used here must stay aligned with x86 target definitions in other backend files, and the fusion/timing assumptions must match the tune flags and machine descriptions used to emit instructions.

## Risks
The logic is full of cross-file contracts: stale processor lists change issue width silently, wrong attribute assumptions skew scheduling, and fusion checks can become wrong when new RTL forms are added. The comments already note approximation limits for newer CPUs such as Zen 5 and some Intel memory-fusion cases.

## Test/Build Signals
There is no standalone test harness in the file. Build signals are its heavy use of generated recognizer/attribute APIs and `IN_TARGET_CODE`, which means regressions usually surface as backend compile failures, scheduler behavior changes, or target-specific codegen diffs rather than local unit-test failures.
