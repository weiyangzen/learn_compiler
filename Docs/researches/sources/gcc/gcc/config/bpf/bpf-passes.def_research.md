# Research: sources/gcc/gcc/config/bpf/bpf-passes.def

## Purpose
This file registers the BPF-specific GIMPLE pass insertion point. It tells GCC to run the CO-RE lowering pass before OpenMP lowering.

## Important APIs/Data Structures
- `INSERT_PASS_BEFORE (pass_lower_omp, 1, pass_lower_bpf_core);` is the full content.
- The registered pass factory is `pass_lower_bpf_core`, implemented in `core-builtins.cc`.

## Control Flow
- During pass-pipeline construction, GCC reads this definition file and injects the BPF pass into the normal pass manager sequence.
- The placement before `pass_lower_omp` ensures CO-RE expression rewriting happens very early on GIMPLE.

## Dependencies
- Depends on GCC pass-manager infrastructure and the existence of `make_pass_lower_bpf_core`.
- Coupled to the implementation in `core-builtins.cc`.

## Integration Points
- Bridges declarative pass scheduling with the BPF CO-RE lowering implementation.
- Affects all BPF compilations, even though the pass itself quickly exits when CO-RE is disabled.

## Risks
- Changing the insertion point can break assumptions in CO-RE tree rewriting if later passes have already canonicalized or lowered the relevant expressions.
- Because the file is declarative and tiny, accidental deletion or duplication would change pipeline behavior without touching implementation code.

## Test/Build Signals
- Pass-dump tests should confirm `bpf_core_lower` appears in the expected pipeline position.
- CO-RE regression tests rely on this early insertion to see attributed field expressions before they are transformed away.
