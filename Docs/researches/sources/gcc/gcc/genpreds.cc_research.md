# Research: sources/gcc/gcc/genpreds.cc

## Purpose

`genpreds.cc` is the GCC generator for operand predicates and machine-specific constraints. Depending on command-line mode, it emits either predicate/constraint declarations in `tm-preds.h`, non-register constraint helpers in `tm-constrs.h`, or full predicate and constraint implementations in `insn-preds.cc`. It validates predicate RTL expressions, normalizes embedded C blocks, computes mode-test placement, classifies constraints, and synthesizes multiple query APIs that later compiler code uses to interpret target constraint strings.

## Important APIs/data structures

- `validate_exp(rtx, const char *, file_location)`
  Checks predicate or constraint expressions for allowed RTL forms and basic path-string syntax.
- `process_define_predicate(md_rtx_info *)`
  Validates each `DEFINE_PREDICATE` or `DEFINE_SPECIAL_PREDICATE`.
- `write_predicate_subfunction(pred_data *)`
  Lifts embedded C blocks from predicates into `static inline` helpers and appends a generated `MATCH_TEST`.
- `needs_variable()`, `mark_mode_tests()`, `add_mode_tests()`
  Analyze predicate expressions to determine which locals are needed and where explicit mode checks must be inserted.
- `write_predicate_expr()` and `write_predicate_stmts()`
  Lower predicate RTL expressions to generated C expressions or statements, including switch-based code for multi-code `MATCH_CODE`.
- `class constraint_data`
  Canonical model for one machine-specific constraint: name, mangled C identifier, location, register class or RTL expression, optional register filter, kind flags, and coarse `maybe_allows_reg` / `maybe_allows_mem` capability flags.
- `add_constraint()`
  Central constraint validator/classifier. It enforces naming rules, duplicate/prefix exclusion, reserved leading letters, expression shape for reserved const-int/const-double classes, and summary bookkeeping.
- `choose_enum_order()`
  Packs constraints into an enum ordering grouped by semantic kind so generated predicates can use compact range checks.
- Output writers such as `write_tm_preds_h()`, `write_tm_constrs_h()`, `write_insn_preds_c()`, `write_lookup_constraint_1()`, `write_reg_class_for_constraint_1()`, and `write_constraint_satisfied_p_array()`
  Emit the public and private generated APIs.

## Control flow

`main()` parses options through `init_rtx_reader_args_cb()` and `parse_option()`. `-h` requests `tm-preds.h`, `-c` requests `tm-constrs.h`, and the default mode emits `insn-preds.cc`. It then streams the machine description with `read_md_rtx(&info)` and dispatches over predicate and constraint definitions only.

For predicate forms, `process_define_predicate()` calls `validate_exp()` on the predicate RTL. Later, when implementation output is requested, `write_one_predicate_function()` transforms embedded C blocks, inserts necessary mode tests, and prints a full boolean function body.

For constraint forms, `process_define_constraint()` and `process_define_register_constraint()` funnel into `add_constraint()`. That function validates characters in names, substitutes `TARGET_MEM_CONSTRAINT` with the target-specific memory letter, rejects collisions and prefix ambiguities, enforces reserved leading-letter semantics for const-int and const-double classes, computes coarse register/memory capability flags from `compute_test_codes()`, and appends the result both to a letter-indexed lookup table and a textual-order list.

After parsing finishes, `choose_enum_order()` groups constraints into a stable enum layout: register, const-int, memory, special memory, relaxed memory, address, and several extra-constraint capability buckets. Output then depends on mode. Header mode emits prototypes, constraint enums, inline wrappers, target constraint structures, register-filter helpers, and classification APIs. Constraint-header mode emits `satisfies_constraint_*` inline predicates for non-register constraints. Default implementation mode emits predicate functions, lookup tables, constraint dispatch arrays, register-class mapping, const-int matchers, and initialization for register filters.

## Dependencies

- MD reader and predicate metadata: `read-md.h`, `gensupport.h`, `pred_data`, `lookup_predicate()`, `FOR_ALL_PREDICATES`
- RTL construction and traversal: `rtl.h`
- Diagnostic pipeline: `errors.h`
- Obstack-backed string/object construction for mangled names and synthesized RTL: `obstack.h`, `rtl_obstack`
- Constraint analysis helpers such as `compute_test_codes()` and `scan_comma_elt()`
- Generated outputs include and depend on backend runtime headers like `tm_p.h`, `recog.h`, `output.h`, `target.h`, and `tm-constrs.h`

## Integration points

- Produces `tm-preds.h`, `tm-constrs.h`, and `insn-preds.cc`, which collectively define the public target predicate/constraint interface used by recognition, reload, register allocation, and operand validation code.
- Shares `TARGET_MEM_CONSTRAINT` handling and constraint-name semantics with other MD generators such as `genoutput.cc`.
- Bridges MD-level `define_register_constraint` filter expressions into runtime `target_constraints` state, including `default_target_constraints` and `this_target_constraints`.
- Emits dispatch helpers like `lookup_constraint()`, `constraint_satisfied_p()`, `reg_class_for_constraint()`, and `get_constraint_type()`, which let later compiler code treat machine-specific constraints through a normalized enum API instead of raw strings.

## Risks

- Predicate correctness depends on subtle mode-test placement. `add_mode_tests()` tries to minimize redundant checks while preserving boolean meaning; mistakes here would silently broaden or narrow target predicates.
- `MATCH_TEST` variable detection is heuristic string scanning in `needs_variable()`. Unusual identifier formatting could cause missing locals or unnecessary temporaries in generated code.
- Constraint ordering is semantically significant because generated range predicates assume contiguous enum segments by kind. Bugs in `choose_enum_order()` would corrupt multiple inline classifiers at once.
- Reserved-letter enforcement for const-int and const-double constraints is strict and shape-dependent; target ports using noncanonical expressions can be rejected even if semantically equivalent.
- Register-filter support introduces target-global mutable state through `this_target_constraints`; incorrect initialization sequencing would affect all later constraint queries.

## Test/build signals

- Generation exits with `FATAL_EXIT_CODE` on parse failure, validation diagnostics (`have_error`), stream flush errors, or `stdout` close errors.
- The parser validates predicate expressions and constraint definitions before emitting code, so a clean generator run is already a significant structural check on target MD quality.
- Output mode flags provide a build signal about intended integration: `-h` for declarations, `-c` for inline non-register constraint helpers, default for implementation code.
- Generated APIs include explicit fallback behavior when no matching constraints exist, such as `constraint_satisfied_p()` returning false or `reg_class_for_constraint()` returning `NO_REGS`, which reduces undefined behavior in sparse-target configurations.
