# Chunk Research: chunk_213cbc24ec8c_0003

Source path: `sources/gcc/gcc/cobol/parse.y`  
Line range: 14160-14429

## Scope

This chunk covers parser helper code rather than grammar productions. It begins at the tail of a prior subscript-bounds helper, defines small semantic validators for references, implements the out-of-line methods for `eval_subject_t`, and defines `field_binary_usage`, the helper that applies COBOL binary/packed `USAGE` clauses to the current field.

The main behavior exposed by this range is semantic checking and code-generation setup for grammar actions elsewhere in `parse.y`: subscript/refmod diagnostics, pointer/numeric/integer requirements, `EVALUATE` subject/object comparison lowering, and binary field type/capacity inference.

## APIs And Helpers

- `subscript_dimension_error(YYLTYPE loc, size_t nsub, const cbl_refer_t *scalar)` emits a dimension-count diagnostic for a reference. If `dimensions(scalar->field)` is zero it reports that the item has no dimensions; otherwise it reports the required dimension count.
- `reject_refmod(YYLTYPE loc, const cbl_refer_t& scalar)` rejects reference-modified operands by checking `scalar.is_refmod_reference()` and emitting `"<name> cannot be reference-modified here"`.
- `require_pointer(YYLTYPE loc, const cbl_refer_t& scalar)` validates `scalar.field->type == FldPointer`; on failure it emits a `USAGE POINTER` diagnostic and returns `false`.
- `require_numeric(YYLTYPE loc, const cbl_refer_t& scalar)` validates `is_numeric(scalar.field)`; on failure it emits a numeric `USAGE` diagnostic and returns `false`.
- `require_integer(YYLTYPE loc, const cbl_refer_t& scalar)` adds an integer-literal check for literal fields via `is_literal` and `is_integer_literal`, then delegates to `require_numeric`.
- `eval_subject_t::eval_subject_t()` creates a conditional temporary result, creates three labels named from the `when`, `yeah`, and `done` skeletons, and initializes `pcol` to `columns.begin()`.
- `eval_subject_t::label(const char skel[])` creates a `LblEvaluate` label at `yylineno`, names it `_eval_<skel>_<symbol-count>`, and registers it through `symbol_label_add(PROGRAM, &label)`.
- `eval_subject_t::compatible(const cbl_field_t *object) const` checks whether the current subject column can be compared with an object field. Exact type matches pass; conditional subjects require conditional objects; non-conditional subjects reject conditional objects but otherwise allow differing non-conditional types.
- `eval_subject_t::compare(int token)` handles `WHEN ANY`, `WHEN TRUE`, and `WHEN FALSE` comparisons against the current subject column.
- `eval_subject_t::compare(relop_t op, const cbl_refer_t& object, bool deciding)` lowers an explicit relational operation for a non-conditional subject and returns either the shared `result` field or a fresh conditional temporary.
- `eval_subject_t::compare(const cbl_refer_t& object, const cbl_refer_t& object2)` handles equality, conditional xnor, and `THRU` range comparisons for the current `EVALUATE` subject.
- `field_binary_usage(YYLTYPE loc, cbl_field_t *field, cbl_field_type_t type, uint32_t capacity, bool signable)` applies a binary or packed usage type to a field, updating attributes, field type, data capacity, blank initial data, and dialect diagnostics as needed. It returns the final `field->type`.

## Control Flow

- The opening lines are the end of an out-of-bounds subscript validator from the previous chunk. After emitting a detailed out-of-range message, it returns `false`; otherwise the helper returns `true`.
- The reference validators are straight-line checks used by grammar actions. They do not call `YYERROR` themselves; callers decide whether a failed boolean should abort the parse action.
- `eval_subject_t` construction is performed when the grammar allocates an `EVALUATE` stack frame. Label creation depends on the current parser line and current symbol-table length.
- `compatible` assumes `pcol` is valid and the current subject has a field. Its asserts mean callers must first verify that a subject column exists when they are parsing variable-length `WHEN ... ALSO ...` object lists.
- `compare(int token)` maps `ANY` to a trivially true conditional by computing true AND true. `TRUE_kw` falls through into the `FALSE_kw` case after switching the comparison register to the true register. The true/false path requires the current subject to be conditional and computes xnor between the subject and the selected true/false field.
- `compare(relop_t, object, deciding)` first checks compatibility, then rejects conditional subjects for explicit relational operations. If `deciding` is true it reuses the object-level `result`; otherwise it creates a fresh conditional temporary for abbreviated logical combinations. On failure it optionally emits a `yydebug` message and returns `nullptr`.
- `compare(object, object2)` first checks compatibility against the first object, then the optional second object. Conditional subjects are compared by xnor and cannot have `object2`. Non-conditional two-object comparisons implement `object <= subject AND subject <= object2`, matching `WHEN a THRU b`. Single-object non-conditional comparisons use equality.
- `field_binary_usage` starts with `infer = true`, then special-cases `FldNumericBinary`, `FldNumericBin5`, and `FldPacked`. `FldNumericBinary` sets `big_endian_e` and intentionally falls through to the `FldNumericBin5` logic.
- For binary/bin5 fields with existing capacity, the helper assumes a prior `PICTURE` and switches on the current field type. Alphanumeric pictures are accepted as a Micro Focus `COMP-X` extension, converted to the requested type, made non-signable, and capacity is converted from bytes to characters using `codeset.stride()`. Numeric-display pictures are converted to the binary type and capacity is recalculated from digit count. Invalid fields are assigned the requested type and explicit capacity.
- For `FldPacked`, the helper treats this branch as `COMP-6`, asserts the scanner did not pass a signable packed-decimal spelling, sets `separate_e`, checks the `MfComp6` dialect extension, then either updates type and packed capacity or reports a packed-decimal/PICTURE conflict.
- If no special branch consumed the request, the final `infer` block updates the field type and, when `capacity > 0`, rejects pre-existing capacity as a binary/PICTURE conflict, applies `signable_e` when requested, and sets the requested capacity.

## State And Data Dependencies

- All diagnostics depend on Bison location state `YYLTYPE loc` and the parser diagnostic API `error_msg`.
- Reference validators depend on `cbl_refer_t` methods and fields: `field`, `name()`, `is_refmod_reference()`, and literal/type predicates from elsewhere.
- Subscript diagnostics depend on `dimensions(cbl_field_t *)`, field names, and reference names. The preceding out-of-bounds helper also depends on `occurs.bounds` and formatted subscript names from the earlier chunk.
- `eval_subject_t` state is declared in `parse_ante.h`: `labels`, `result`, `abbr_relop`, `columns`, and iterator `pcol`. Inline methods outside this chunk append subjects, rewind columns, advance `pcol`, call `parser_if`/`parser_else`/`parser_fi`, and jump to the next `WHEN` label.
- `EVALUATE` lowering depends on global parser/codegen helpers and registers: `new_temporary`, `very_true_register`, `very_false_register`, `field_at`, `parser_logop`, `parser_relop`, `parser_label_label`, `parser_label_goto`, and `symbol_label_add`.
- Label generation depends on `PROGRAM`, `LblEvaluate`, `yylineno`, `symbols_begin()`, `symbols_end()`, `HOST_SIZE_T_PRINT_UNSIGNED`, and `fmt_size_t`.
- `field_binary_usage` mutates `cbl_field_t` state: `type`, `usage` indirectly through `symbol_field_type_update`, `attr`, `data.capacity()`, `data.digits`, `data.rdigits`, `codeset`, and initial data via `blank_initial`.
- Binary and packed typing depends on `symbol_field_type_update`, `type_capacity`, `dialect_ok`, `gcc_assert`, `is_numeric`, `is_literal`, `is_integer_literal`, `is_conditional`, and constants/attributes such as `FldNumericBinary`, `FldNumericBin5`, `FldAlphanumeric`, `FldNumericDisplay`, `FldInvalid`, `FldPacked`, `FldPointer`, `FldConditional`, `big_endian_e`, `signable_e`, and `separate_e`.

## Dependencies And Call Sites

- `field_binary_usage` is called by `usage BINARY_INTEGER ... is_signed` and `usage COMPUTATIONAL ... native` grammar actions around lines 4785 and 4792. The caller then passes the returned type through the surrounding `usage_clause` type-update path.
- `subscript_dimension_error` is called from table/scalar grammar paths around lines 5898, 6981, 6992, 7574, 7798, and 8367 when a reference has too many, too few, or inapplicable subscripts.
- `reject_refmod` is used in `RETURNING`, `BASED`, `FREE`, and `ADDRESS OF` contexts around lines 5917, 5928, 5929, 6346, and 6352.
- `require_pointer` is used by pointer-returning/based procedure grammar around lines 5918 and 5931.
- `require_integer` is used for reference-modification bounds and other integer-only expressions around lines 7028, 7029, 7035, 7743, and 7752.
- `require_numeric` is used directly through a validation lambda around line 10888 as well as through `require_integer`.
- `eval_subject_t` methods are driven by the `evaluate`, `eval_subjects`, `eval_when`, `eval_obj_col`, `eval_abbrs`, and `eval_abbr` grammar productions around lines 6699-6971. Those productions manage subject/object counts, report incomplete or excessive `WHEN` phrases, and call the compare/decide helpers in this chunk.
- `parser_logop` and `parser_relop` require conditional targets; this chunk satisfies that by allocating `FldConditional` temporaries for `eval_subject_t::result`, abbreviated comparisons, and range endpoints.

## Risks And Edge Cases

- `subscript_dimension_error` assumes `scalar` and `scalar->field` are non-null. Callers must not pass failed or empty references.
- `reject_refmod`, `require_pointer`, `require_numeric`, and `require_integer` only emit diagnostics and return status. Callers that ignore the return value may continue after semantic errors.
- `require_integer` checks integer-ness only for literal fields; non-literal numeric fields pass even if they may contain fractional values at runtime. That appears intentional for COBOL data-item validation but is a semantic boundary worth preserving.
- `eval_subject_t::compatible` permits comparison between different non-conditional concrete types. Later `parser_relop`/`cobol_compare_relop` must handle conversions and invalid combinations correctly.
- Several `eval_subject_t` methods rely on asserts for internal invariants, especially valid `pcol`, conditional subjects for TRUE/FALSE, and no `object2` for conditional subjects. In non-assert builds, bad grammar-state coordination could become codegen misuse rather than an early abort.
- `eval_subject_t::compare(relop_t, ...)` returns `nullptr` for conditional subjects or incompatibility. Some grammar paths check and call `YYERROR`, but `decide(relop_t, ...)` in `parse_ante.h` advances `pcol` even when comparison failed, so caller-side diagnostics are important.
- `field_binary_usage` sets `big_endian_e` for `FldNumericBinary` before knowing whether the later update succeeds. If type update fails silently in an unhandled branch, the attribute may remain on a field that later reports an error elsewhere.
- The `FldInvalid` branch in binary/bin5 handling asserts the final type is `FldNumericBin5`, even though this branch is reachable from the `FldNumericBinary` fallthrough. This may rely on caller capacity/type combinations or `symbol_field_type_update` behavior outside the chunk and should be checked in file-level analysis.
- Capacity conversion divides by `field->codeset.stride()`. Correctness assumes stride is nonzero and already initialized consistently by PICTURE or VALUE parsing.
- `FldPacked` sets `separate_e` before confirming `symbol_field_type_update` succeeds. A conflict leaves a diagnostic, but the field has already been mutated.
- `field_binary_usage` often calls `symbol_field_type_update` without checking the boolean result outside the packed branch. Some conflicts may be reported later by surrounding `field_type_update` or capacity checks rather than at the exact mutation point.

## Unresolved Cross-Chunk References

- The complete subscript range validator begins before line 14160, so its inputs, loop structure, and full out-of-bounds rules are outside this chunk.
- The `eval_subject_t` class definition and inline `decide`, `decided`, label-writing, append, and rewind methods are in `parse_ante.h`, not this source range.
- The grammar productions that call these helpers are outside this chunk, especially `EVALUATE` handling around lines 6699-6971 and `USAGE` parsing around lines 4760-4820.
- The implementations and exact failure modes of `parser_logop`, `parser_relop`, `parser_if`, `parser_else`, `parser_fi`, and `parser_label_goto` are outside `parse.y`.
- `symbol_field_type_update`, `type_capacity`, `blank_initial`, and charset/capacity semantics are defined in other files or earlier included code and determine whether `field_binary_usage` mutations are fully valid.
- Dialect feature controls for `MfCompX` and `MfComp6` are not visible here; this chunk only invokes `dialect_ok`.
- The scanner mapping from COBOL spellings such as `COMP`, `COMP-5`, `COMP-X`, `COMP-6`, `PACKED-DECIMAL`, and `BINARY-INTEGER` to `type`, `capacity`, and `signable` inputs is outside this range.
