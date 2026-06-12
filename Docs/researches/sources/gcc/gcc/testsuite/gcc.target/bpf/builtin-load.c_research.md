# Research: sources/gcc/gcc/testsuite/gcc.target/bpf/builtin-load.c

## Purpose
This target-specific compile test drives __builtin_bpf_load_byte, __builtin_bpf_load_half, __builtin_bpf_load_word through the frontend and backend so emitted code, lowering choices, or operand constraints stay stable.

## Important APIs/Data Structures
- Builtins/intrinsics under test: `__builtin_bpf_load_byte, __builtin_bpf_load_half, __builtin_bpf_load_word`.
- Defined functions/entry points: `foo`.
- Harness mode: `compile` with options `"-O0 -std=gnu99 -masm=normal"`.
- Backend assertions are expressed through dg-final scan directives (scan-assembler=2).

## Control Flow
The compiler mainly needs to lower `foo`. There is little or no interesting runtime behavior; instead, the test relies on the generated assembly matching the dg-final scan expectations after optimization.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `bpf` target backend selected by the path. It also depends on frontend recognition and backend lowering for __builtin_bpf_load_byte, __builtin_bpf_load_half, __builtin_bpf_load_word.

## Integration Points
The case plugs into the BPF backend, BTF/CO-RE emission paths, and DejaGnu scans that validate emitted instructions or diagnostics.

## Risks
BPF tests are sensitive to verifier constraints, pseudo-C vs normal assembly dialects, endianness, and CO-RE/BTF metadata generation. The scan-based oracle is brittle if instruction spelling or harmless scheduling changes.

## Test/Build Signals
DejaGnu requests `compile`. Key options are `"-O0 -std=gnu99 -masm=normal"`. Pass/fail is partly determined by dg-final assembler scans.
