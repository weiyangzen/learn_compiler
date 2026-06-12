# Research: sources/gcc/gcc/testsuite/gcc.target/bpf/core-support.h

## Purpose
This header provides the shared type fixtures and helper macros used by the BPF CO-RE tests to trigger GCC's BTF, type-preservation, and enum-preservation builtins in a controlled way.

## Important APIs/Data Structures
- Builtins/intrinsics under test: `__builtin_btf_type_id, __builtin_preserve_type_info, __builtin_preserve_enum_value`.
- Typedefs or packed scalar/vector aliases: `named_struct_tdef, e, enum_tdef, int_tdef, void_ptr_tdef, restrict_ptr_tdef, a, struct_ptr_tdef`.
- Declared tagged types: `struct my_struct, union my_union, enum my_enum, struct my_complex_struct, enum named_ue64, enum named_se64, enum named_ue, enum named_se, and 3 more`.
- Local macros used to shape the test: `COMPOSE_VAR, bpf_type1, bpf_type, bpf_core_type_id_local, bpf_core_type_id_target, bpf_core_type_exists, bpf_core_type_matches, bpf_core_type_size, and 2 more`.

## Control Flow
The header has no independent runtime path. Its declarations and macros expand inside consumer tests, where they synthesize builtin expressions, type references, and constants that later passes inspect.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `bpf` target backend selected by the path. It also depends on frontend recognition and backend lowering for __builtin_btf_type_id, __builtin_preserve_type_info, __builtin_preserve_enum_value.

## Integration Points
The header integrates through textual inclusion into the adjacent BPF tests, giving multiple translation units a common set of representative types and CO-RE helper macros.

## Risks
BPF tests are sensitive to verifier constraints, pseudo-C vs normal assembly dialects, endianness, and CO-RE/BTF metadata generation.

## Test/Build Signals
The main signal is whether the translation unit compiles or assembles successfully under the declared target options.
