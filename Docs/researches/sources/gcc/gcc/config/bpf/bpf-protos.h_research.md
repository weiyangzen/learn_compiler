# Research: sources/gcc/gcc/config/bpf/bpf-protos.h

## Purpose
This header centralizes exported function declarations for the BPF backend. It exposes target hooks, assembly printers, prologue/epilogue expanders, memory-operation expanders, and the CO-RE lowering pass constructor.

## Important APIs/Data Structures
- Backend hooks declared from `bpf.cc` include `bpf_initial_elimination_offset`, `bpf_output_call`, `bpf_target_macros`, `bpf_print_operand`, `bpf_print_operand_address`, `bpf_expand_prologue`, `bpf_expand_epilogue`, and `bpf_expand_cbranch`.
- `const char *bpf_output_move (rtx *operands, const char *templ);` lets machine descriptions attach CO-RE relocation emission to move patterns.
- `gimple_opt_pass *make_pass_lower_bpf_core (gcc::context *ctxt);` exports the BPF-specific GIMPLE pass.
- `bool bpf_expand_cpymem (rtx *, bool);` and `bool bpf_expand_setmem (rtx *);` expose inline memory-op expansion helpers.

## Control Flow
- This file has no runtime logic; it provides declarations so the machine description, target macros, and other backend units can call into `bpf.cc` and `core-builtins.cc`.

## Dependencies
- Depends on GCC core types like `HOST_WIDE_INT`, `rtx`, `machine_mode`, `cpp_reader`, and `gimple_opt_pass`.
- Tied directly to definitions in `bpf.cc` and the pass implementation in `core-builtins.cc`.

## Integration Points
- Included by `bpf.h` consumers, BPF implementation files, and potentially generated machine-description support code.
- Serves as the boundary between handwritten backend C++ and GCC’s macro-based target interface.

## Risks
- Prototype drift causes compile failures or, worse, subtle mismatches in constness or return types.
- Because many declarations correspond to target hooks, incorrect signatures can break macro substitutions in confusing ways.

## Test/Build Signals
- Backend compilation is the primary signal; all declarations here must match their definitions exactly.
- Any change should be followed by rebuilds of the BPF backend and targeted codegen tests for the affected hooks.
