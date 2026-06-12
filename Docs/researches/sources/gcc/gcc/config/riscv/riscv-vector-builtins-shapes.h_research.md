# Research: sources/gcc/gcc/config/riscv/riscv-vector-builtins-shapes.h

## Purpose
This header declares the exported RVV `function_shape` singletons used by the builtin generator. It is the public shape registry that lets declarative builtin entries select how instances are enumerated, named, and checked without embedding that logic directly in the inventory file.

## Important APIs and Data Structures
- `namespace shapes` contains `extern const function_shape *const ...` declarations for all published shape objects.
- The registry covers:
  - core RVV families such as `vsetvl`, `loadstore`, `indexed_loadstore`, `alu`, `widen_alu`, `narrow_alu`, `move`, `mask_alu`, and reduction shapes,
  - tuple/helper shapes such as `misc`, `vset`, `vget`, `vcreate`, `read_vl`, `fault_load`, `vlenb`, and segment load/store shapes,
  - crypto-specific shapes,
  - SiFive vendor-extension shapes.
- Unlike `bases.h`, this file describes API-construction strategy rather than lowering semantics.

## Control Flow
- The header itself has no runtime behavior.
- Its compile-time role is registry exposure:
  - a consumer includes the header,
  - `functions.def` references a shape name,
  - the generator resolves that name to one of these singleton declarations,
  - `riscv-vector-builtins-shapes.cc` provides the actual object implementing build/name/check behavior.

## Dependencies
- Like `bases.h`, the header assumes `function_shape` is already declared by previously included RVV builtin framework headers.
- It depends on `riscv-vector-builtins-shapes.cc` for all definitions and on the declarative inventory for consistent use of the exported names.
- Semantically it is tied to shared builder infrastructure in `riscv-vector-builtins.h`, even though that dependency is indirect in this header.

## Integration Points
- `riscv-vector-builtins-functions.def` selects these shapes per intrinsic family.
- `riscv-vector-builtins-shapes.cc` defines the singleton objects and their behavior.
- The broader RVV builtin builder combines these shape objects with `function_base` objects from `bases.h` and operand descriptors from the metadata layer to emit GCC builtin declarations.
- Adding a new intrinsic family with novel naming or validation rules typically requires a new declaration here, a new implementation in the `.cc` file, and new `DEF_RVV_FUNCTION` entries.

## Risks
- Sync drift between this header and `riscv-vector-builtins-shapes.cc` is the primary risk.
- Because the file is only a flat extern registry, reviewers cannot infer semantics or correctness without checking the implementation file.
- Extension-specific shapes increase the exported surface, so accidental name reuse or omission can break only a narrow extension family and escape casual review.
- Declarative consumers rely on exact spellings; simple renames have broad blast radius.

## Test/Build Signals
- Successful compilation requires `function_shape` visibility before inclusion.
- Successful linkage requires matching definitions for every declared shape singleton.
- Healthy integration is indicated when all `SHAPE` references in the declarative inventory resolve and produce expected intrinsic names during RVV builtin generation.
- No tests or builds were run during this research task.
