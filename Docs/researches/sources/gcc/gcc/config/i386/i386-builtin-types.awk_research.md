# Research: sources/gcc/gcc/config/i386/i386-builtin-types.awk

## Purpose
This AWK generator converts the declarative builtin type catalog in `i386-builtin-types.def` into compact C tables and enums used by the x86 builtin-registration code. Its goal is to centralize type definitions while producing storage-efficient generated data.

## Important APIs/data structures
- Validation helpers: `do_error`, `check_type`, `attribute_mode`
- Accumulator arrays for primitives, vectors, pointers, const pointers, function signatures, and aliases
- Generated outputs:
  - `enum ix86_builtin_type`
  - `DEFINE_BUILTIN_PRIMITIVE_TYPES`
  - `ix86_builtin_type_vect_mode[]`
  - `ix86_builtin_type_vect_base[]`
  - `ix86_builtin_type_ptr_base[]`
  - `enum ix86_builtin_func_type`
  - `ix86_builtin_func_args[]`
  - `ix86_builtin_func_start[]`
  - `ix86_builtin_func_alias_base[]`

## Control flow
1. Initializes counters and AWK field splitting in `BEGIN`.
2. Skips blank/comment lines.
3. For each directive kind (`DEF_PRIMITIVE_TYPE`, `DEF_VECTOR_TYPE`, `DEF_POINTER_TYPE`, `DEF_FUNCTION_TYPE`, `DEF_FUNCTION_TYPE_ALIAS`), validates arity and referential integrity, then appends metadata into in-memory arrays.
4. On unknown directives or undefined references, records an error and exits nonzero in `END`.
5. If parsing succeeded, prints C code for enums, macros, and compact parallel arrays representing the builtin type system.

## Dependencies
- Consumes the directive language used by `i386-builtin-types.def`.
- Assumes type expressions fit AWK's simple tokenization rules, noted explicitly in comments.

## Integration points
- Build-time code generator in the x86 backend pipeline.
- Its output must match the expectations of code that registers builtins and of headers that expose corresponding vector/intrinsic types.

## Risks
- The parser is intentionally simple; unexpected whitespace or multi-token type expressions can break generation.
- Referential integrity across many directives is validated only by this generator.
- Generated array layout is compact but not self-describing, so off-by-one mistakes would be hard to diagnose downstream.

## Test/build signals
- The strongest signal is a successful generation run over `i386-builtin-types.def`.
- Backend compilation of the generated C and builtin registration tests provide downstream validation.
