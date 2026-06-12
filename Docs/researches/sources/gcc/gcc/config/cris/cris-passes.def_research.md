# Research: sources/gcc/gcc/config/cris/cris-passes.def

## Purpose
This file inserts a CRIS-specific RTL optimization pass into GCC’s pass pipeline. Despite its small size, it is the target’s formal declaration that `pass_cris_postdbr_cmpelim` must run after delay-slot handling.

## Important APIs/Data Structures
The sole interface is `INSERT_PASS_AFTER (pass_delay_slots, 1, pass_cris_postdbr_cmpelim);`. That macro call names the existing anchor pass, a placement count, and the CRIS-specific pass factory product.

## Control Flow
During pass-list construction, GCC reads this definition and splices `pass_cris_postdbr_cmpelim` after `pass_delay_slots`. The runtime control flow then executes the CRIS comparison-elimination pass after delay-slot transformations have taken place, which is exactly when CRIS can reason about the post-delay-branch RTL shape.

## Dependencies
The pass itself is created by `make_pass_cris_postdbr_cmpelim`, declared in `cris-protos.h` and implemented in `cris.cc`. The file is not discovered automatically; `config/cris/t-cris` explicitly appends it to `PASSES_EXTRA`.

## Integration Points
This file is the build-system bridge between CRIS backend code and GCC’s target pass manager. `t-cris` ensures the definition is visible during build, and `cris.cc` provides the concrete pass implementation. Any CRIS optimization that depends on post-delay-slot RTL timing is coordinated through this insertion point.

## Risks
Pass ordering is the main risk. If the named anchor pass changes semantics, disappears, or moves relative to other RTL cleanup passes, the CRIS pass may run too early or too late. Because the file is declarative, such issues often surface as behavioral regressions rather than immediate compile errors.

## Test/Build Signals
`config/cris/t-cris` contains `PASSES_EXTRA += $(srcdir)/config/cris/cris-passes.def`, which is the direct build signal that this file matters. A broken insertion usually appears as pass-registration failures or changed CRIS RTL/codegen behavior after delay-slot processing.
