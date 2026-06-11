# Research: sources/binutils-gdb/gdb/eval.c

Source group: `group-000300-6fc1465fc754`
Grouped report: `Docs/researches/groups/group-000300-6fc1465fc754_research.md`

## `sources/binutils-gdb/gdb/eval.c`
- Purpose: visible portion implements much of expression evaluation in GDB: parsing helpers, operation dispatch, overload resolution, address/sizeof/cast specializations, pointer math, watchpoint value capture, Objective-C message sends, and function-call evaluation.
- Important symbols: top-level helpers like `parse_and_eval`, `parse_and_eval_address`, `fetch_subexp_value`, `evaluate_subexp_do_call`, `evaluate_var_value`, and `evaluate_var_msym_value`; language-semantics helpers `unop_promote`, `binop_promote`, `ptrmath_type_p`; many `expr::operation::evaluate*` overrides define behavior for AST node types.
- Dependencies: deeply integrated with symbols/types/values, language frontends, inferior calls, frame/register access, overload resolution, RTTI support, user registers, and Objective-C runtime hooks. It is one of the main consumers of type and value abstractions across GDB.
- Integration role: this is the execution engine behind parsed expressions, including special no-side-effect modes used for `whatis`, completion, watchpoints, and type queries.
- Risks: semantics depend on language, `noside` mode, dynamic typing, overloaded operators, and live inferior memory. The visible code has many special cases for C++, Objective-C, arrays, member pointers, dynamic types, and GNU ifuncs. Incorrect promotion/coercion or side-effect suppression would produce user-visible mis-evaluation.
- Study notes: separate “evaluate normally” from “evaluate for address/sizeof/cast” and from `EVAL_AVOID_SIDE_EFFECTS`; much complexity comes from carrying those modes through the same AST. The visible chunk is not just arithmetic evaluation, but also overload selection and runtime-assisted calls.
