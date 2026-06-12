# Research: sources/gcc/gcc/genrecog.cc

## Purpose

`genrecog.cc` is a GCC generator that reads machine-description RTL patterns and emits the recognition code used by the compiler backend. Its primary products are the generated `recog`, `split_insns`, and `peephole2_insns` routines plus helper subroutines and optional pattern routines. The file does three jobs in one pipeline: it validates `.md` patterns, converts them into an internal decision-tree representation, and prints optimized C++ matching code.

## Important APIs and Data Structures

### Core pattern and position modeling

- `position` identifies one reachable RTL location relative to the input root `x0`. It tracks parentage, traversal kind (`POS_PEEP2_INSN`, `POS_XEXP`, `POS_XVECEXP0`), instruction id, depth, and a unique position id.
- `next_position`, `compare_positions`, and `common_position` create and compare these canonical locations so the matcher can reason about shared subtrees and reusable pattern fragments.
- `find_operand` and `find_matching_operand` scan RTL trees to resolve `MATCH_*` references and matching constraints during validation.

### Validation and predicate handling

- `validate_pattern` performs most front-end checking for machine-description correctness: constraint legality, duplicate-before-definition checks, mode mismatches, suspicious modeless operands, `vec_select` consistency, and destination operand restrictions.
- `predicate_name`, `special_predicate_operand_p`, `constraints_supported_in_insn_p`, and `lookup_predicate`-driven checks control how predicates affect validation and later matching.

### Decision-tree IR

- `rtx_test` is the central test IR. It models code/mode checks, integer field checks, vector length tests, predicate calls, duplicate checks, C conditions, operand assignment, pattern-routine calls, and terminal acceptance.
- `transition` links one test outcome to a target `state`, including label sets and whether a transition is optional.
- `decision` owns a test and its outgoing transitions.
- `state` is a linear list of decisions tried in order; failure falls through to later decisions, and total failure means the match fails.
- `acceptance_type` describes a terminal action: successful `RECOG`, `SPLIT`, `PEEPHOLE2`, `SUBPATTERN`, or delegation to a generated subroutine.

### Pattern-sharing and subroutine extraction

- `parameter`, `pattern_routine`, `pattern_use`, `merge_pattern_info`, `merge_state_result`, and `merge_state_info` support structural deduplication across states.
- This layer can generalize shared logic by turning constants into parameters for mode/code/int-like tests, then emit reusable `patternN(...)` helper routines.
- Separate subroutine splitting is handled by `find_subroutines` and `create_subroutine`, which break oversized trees into `recog_N`, `split_N`, or `peephole2_N` helpers.

### Output generation state

- `output_state` tracks which RTL positions map to which temporary `xN` variables and which are already materialized.
- `write_header`, `print_pattern`, `print_subroutine`, `print_state`, `print_decision`, and related helpers lower the IR into generated C++.

## Control Flow

1. `main` initializes MD reading via `init_rtx_reader_args_cb`, opens output files via `handle_arg`, and emits file headers with `write_header`.
2. It iterates through machine-description entries using `read_md_rtx`.
3. For each relevant definition:
   - `DEFINE_INSN` becomes a `RECOG` pattern rooted in `insn_root`.
   - `DEFINE_SPLIT` becomes a `SPLIT` pattern rooted in `split_root`.
   - `DEFINE_PEEPHOLE2` becomes a `PEEPHOLE2` pattern rooted in `peephole2_root`.
4. Each pattern is normalized (`add_implicit_parallel` or `get_peephole2_pattern`), checked by `validate_pattern`, and inserted through `match_pattern`.
5. `match_pattern` builds a fresh state tree with `match_pattern_1`/`match_pattern_2`, then merges it into the existing root tree when `merge_states_p` is enabled.
6. After all patterns are loaded, `optimize_subroutine_group` runs tree cleanups:
   - optional-transition collapse,
   - common-subexpression hoisting (`cse_tests`),
   - local simplification (`simplify_tests`),
   - operand-position propagation (`find_operand_positions`),
   - stats reporting to `stderr`.
7. If pattern routines are enabled, `split_out_patterns` performs bottom-up pattern sharing and rewrites matching states into `patternN(...)` calls where profitable.
8. `print_subroutine_group` then optionally extracts large subtrees into subroutines and emits final matching code.
9. `main` closes the generated header and output streams, returning failure on MD errors or file-close failures.

## Dependencies

### Included headers and GCC infrastructure

- The file depends on GCC generator/runtime headers such as `read-md.h`, `gensupport.h`, `rtl.h`, `errors.h`, `tm.h`, `coretypes.h`, and `system.h`.
- It relies heavily on RTL access macros and enums like `GET_CODE`, `GET_MODE`, `XEXP`, `XVECEXP`, `XINT`, `XWINT`, `GET_RTX_FORMAT`, `GET_RTX_LENGTH`, `MATCH_OPERAND`, `DEFINE_INSN`, and related machine-description forms.
- It uses generator-side services such as `lookup_predicate`, `get_c_test`, `maybe_eval_c_test`, `read_md_rtx`, `init_rtx_reader_args_cb`, and diagnostics like `error_at`/`message_at`.

### Internal assumptions

- The generator uses global mutable state such as `num_operands`, `num_positions`, `root_pos`, `patterns`, `output_files`, and `header`.
- Several optimization toggles are compile-time constants in this file, so generated structure depends on local policy choices like `use_pattern_routines_p`, `use_subroutines_p`, and `force_unique_params_p`.

## Integration Points

- Input integration is the machine-description reader callback path driven by `init_rtx_reader_args_cb` and `read_md_rtx`.
- Output integration is the generated recognizer code and header declarations:
  - `recog` and `recog_N` helpers,
  - `split_insns` and `split_N` helpers,
  - `peephole2_insns` and `peephole2_N` helpers,
  - `patternN` helper routines when sharing is enabled.
- Generated split and peephole2 matches call external emit-side entrypoints declared here as:
  - `gen_split_<index>(rtx_insn *, rtx *)`
  - `gen_peephole2_<index>(rtx_insn *, rtx *)`
- `RECOG` integration includes special handling for optional trailing clobbers via `remove_clobbers` and the `pnum_clobbers` contract used by the generated recognizer.
- The generated output expects surrounding GCC infrastructure such as `recog_data`, `peep2_next_insn`, `peep2_current_count`, predicate functions, and RTL helper macros.

## Risks

- The correctness surface is large: validation, tree construction, test hoisting, pattern sharing, subroutine extraction, and pretty-printing all transform the same semantics, so a mistake in any stage can silently generate wrong recognizers.
- Many decisions rely on subtle safety rules, especially in `safe_to_hoist_p`, predicate/mode interactions, `MATCH_DUP` operand ordering, and peephole2 instruction-count checks.
- Pattern sharing is heuristic and bounded by `MAX_PATTERN_PARAMS`, `MIN_COMBINE_COST`, and uniqueness rules; it can miss profitable sharing or over-specialize depending on input shape.
- The generator is stateful and non-reentrant due to global variables and shared containers.
- Output behavior depends on local policy constants near the top of the file; changing them can materially affect compile time, object size, and debuggability of generated recognizer code.
- `validate_pattern` catches many MD issues, but some warnings are heuristic rather than fatal, so malformed or suspicious patterns can still proceed into code generation.

## Test and Build Signals

- The file contains no self-tests; its immediate verification signals are generator-time diagnostics and successful emission of output files.
- `optimize_subroutine_group` prints per-routine statistics to `stderr`, including decision count, longest path, and longest backtrack. Those numbers are a useful signal when generator changes alter recognizer complexity.
- `main` fails fast on MD parsing/validation errors through `have_error` and returns `FATAL_EXIT_CODE` on initialization or output-close failures.
- `handle_arg` supports output/header file selection, which indicates this generator is intended to run in a larger build rule that captures multiple generated outputs.
- Successful build integration depends on the emitted code compiling against GCC backend headers included by `write_header`, so generated-file compilation is the practical downstream validation step.
