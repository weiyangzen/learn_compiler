# Research: sources/gcc/gcc/function-tests.cc

## Purpose

This file contains GCC selftests for function construction and transformation pipelines. It verifies that GCC can build function declarations, lower a trivial function from generic trees to GIMPLE, build a CFG, convert to SSA, expand to RTL, and run range-analysis selftests with an active current function.

## Important APIs/Data Structures

- Selftest scaffolding under `namespace selftest` and `#if CHECKING_P`.
- Function builders:
  - `make_fndecl`
  - `build_trivial_generic_function`
  - `build_trivial_high_gimple_function`
- Pipeline helpers:
  - `build_cfg`
  - `convert_to_ssa`
  - `get_real_block`
  - `verify_three_block_cfg`
  - `verify_three_block_gimple_cfg`
  - `verify_three_block_rtl_cfg`
- Test entry points:
  - `test_fndecl_int_void`
  - `test_fndecl_float_intchar`
  - `test_gimplification`
  - `test_building_cfg`
  - `test_conversion_to_ssa`
  - `test_ranges`
  - `test_expansion_to_rtl`
  - dispatcher `function_tests_cc_tests`
- Key GCC data structures and APIs:
  - `tree`, `FUNCTION_DECL`, `FUNCTION_TYPE`, `BIND_EXPR`, `RETURN_EXPR`
  - `function`, `basic_block`, `edge`, CFG accessors
  - GIMPLE builders and passes such as `gimplify_function_tree`, `make_pass_lower_cf`, `make_pass_build_cfg`, `make_pass_build_ssa`
  - RTL expansion with `make_pass_expand`, `init_function_start`, `print_rtx_function`
  - selftest assertions such as `ASSERT_EQ`, `ASSERT_TRUE`, `ASSERT_STR_CONTAINS`

## Control Flow

The file builds a staged validation pipeline around a trivial function `int test_fn(void) { return 42; }`:

1. `make_fndecl` builds function types using fixed-arity or varargs helpers and wraps them in `build_fn_decl`.
2. `build_trivial_generic_function` constructs a `FUNCTION_DECL`, result decl, block, statement list, assignment of `42`, and return expression in generic tree form.
3. `build_trivial_high_gimple_function` calls `gimplify_function_tree` on that generic tree.
4. `build_cfg` runs the lower-control-flow pass and then the CFG-building pass inside `push_cfun`/`pop_cfun`.
5. `convert_to_ssa` runs the SSA builder pass in the same current-function pattern.
6. Verification helpers assert that the resulting CFG has exactly entry, one real block, and exit, then inspect either GIMPLE statements or RTL insns in the real block.
7. `test_expansion_to_rtl` creates a cgraph node, runs expansion, and sanity-checks both CFG shape and pretty-printed RTL output.
8. `function_tests_cc_tests` invokes all test cases.

`test_ranges` is a special case: it pushes `cfun`, runs range-related selftests before and after CFG/SSA construction, and then pops `cfun`.

## Dependencies

- A large cross-section of GCC internals: trees, CFG, GIMPLE, SSA, RTL, dominance, aliases, cgraph, pass infrastructure, selftest helpers, and printing utilities.
- `CHECKING_P` must be enabled or the whole file is excluded.
- Global pass factory access via `g`.
- Range test hooks: `range_tests`, `range_op_tests`, `relation_tests`, and `gimple_range_tests`.

## Integration Points

- Exercises the same pass constructors and IR transitions used by normal compilation, but in an isolated selftest environment.
- Verifies that selftest utilities can fabricate minimal functions that are still acceptable to GCC middle-end and backend passes.
- Connects tree construction, control-flow lowering, CFG creation, SSA conversion, cgraph setup, RTL expansion, and RTL pretty-printing in one place.
- Provides a reusable pattern for future selftests that need a live `function *` and a minimally valid IR pipeline.

## Risks

- The file depends on broad internal APIs, so unrelated refactors in passes, CFG layout, or pretty-printer output can break tests.
- Some checks intentionally avoid over-specifying target-dependent RTL details, but the expansion path still assumes enough invariants to be portable across targets.
- The helper-generated trivial function is intentionally simple; it may not expose bugs that only appear with parameters, locals, EH, or complex control flow.
- The pretty-print assertions in `test_expansion_to_rtl` are brittle with respect to textual dump format changes.

## Test/Build Signals

- This file is itself a selftest source and only participates when checking-enabled builds compile and run GCC selftests.
- Passing signals include successful assertion of:
  - function decl structure
  - GIMPLE body layout
  - three-block CFG invariants
  - SSA return value shape
  - range-test execution with a current function
  - RTL CFG and dump sanity
- Failures are precise because each stage has dedicated assertions rather than one end-to-end opaque test.
