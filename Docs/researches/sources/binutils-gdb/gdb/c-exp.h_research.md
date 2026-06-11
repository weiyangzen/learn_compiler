# Research: sources/binutils-gdb/gdb/c-exp.h

Source group: `group-000287-dd15df941983`
Grouped report: `Docs/researches/groups/group-000287-dd15df941983_research.md`

## `sources/binutils-gdb/gdb/c-exp.h`
- Purpose: declares C-family expression operation nodes, especially string/Objective-C/OpenCL-specific evaluation behavior.
- Important symbols:
  - `c_string_operation`: evaluates `OP_STRING`, storing `(c_string_type_values, vector<string>)`.
  - Objective-C nodes: `objc_nsstring_operation`, `objc_selector_operation`, `objc_msgcall_operation`.
  - OpenCL helpers: `opencl_cast_type_operation`, templated `opencl_binop_operation`, specialized assign/relop aliases, `opencl_structop_operation`, logical binop/not, ternary conditional.
  - External evaluators: `opencl_value_cast`, `eval_opencl_assign`, `opencl_relop`, `opencl_logical_not`.
- Dependencies: relies on the expression operation framework from `expop.h`, Objective-C language support, and the generic `value`/`expression` APIs.
- Integration role: parser output can instantiate these operation classes directly; each node encapsulates opcode identity plus custom evaluation semantics.
- Risks:
  - `opencl_binop_operation` evaluates RHS using `lhs->type()` as expected type; that coupling is intentional but language-specific and easy to overlook when debugging type coercions.
  - Only declarations are present here; behavior for several nodes depends on out-of-line implementations not shown.
- Study notes: useful as a map of which opcodes need custom C/OpenCL/ObjC handling instead of generic expression evaluation.
