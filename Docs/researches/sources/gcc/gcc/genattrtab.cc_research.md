# Research: sources/gcc/gcc/genattrtab.cc

## Purpose

`genattrtab.cc` is a GCC generator program that reads machine-description RTL (`.md`) records and emits attribute-computation code used by instruction recognition, branch shortening, delay-slot handling, and scheduler automata. Its main output is a family of generated functions such as `get_attr_<name>`, plus helper routines for delay-slot eligibility, constant delay-slot queries, length alignment metadata, DFA instruction codes, and default scheduling latency. The file is unusual among GCC generators because it deliberately splits output across three generated files to reduce compile-time and memory bottlenecks: a general attribute file, a DFA-specific file, and a latency-specific file.

## Important APIs and Data Structures

The central in-memory model is built around a few linked structures:

- `insn_def` records each relevant machine-description form (`DEFINE_INSN`, `DEFINE_PEEPHOLE`, `DEFINE_ASM_ATTRIBUTES`) with its RTL, instruction code, source location, alternative count, and vector index for attached attributes.
- `attr_desc` models one attribute definition, including name, enum/type metadata, default value, whether it is numeric or constant-per-compiler-run, and whether it is a special internal attribute that should not generate a normal `get_attr_*`.
- `attr_value` interns a concrete or computed attribute value and owns the list of instructions that use it.
- `insn_ent` links a specific instruction definition into an `attr_value` bucket.
- `delay_desc` stores each `DEFINE_DELAY` for later lowering into internal synthetic attributes.
- `insn_reserv` and `bypass_list` capture `DEFINE_INSN_RESERVATION` and `DEFINE_BYPASS` constructs for scheduler/DFA-related attribute generation.

There is also a custom sharing layer:

- `attr_rtx` / `attr_rtx_1` build partially interned RTL nodes for attribute expressions.
- `attr_string` interns strings and canonicalizes pointers so later equality checks can often use pointer identity instead of `strcmp`.
- `attr_hash_table` is the shared hash table for both strings and RTL nodes.

Key generator entry points and emitters include:

- `gen_attr`, `gen_insn`, `gen_delay`, `gen_insn_reserv`, `gen_bypass`: readers that translate MD records into the in-memory model.
- `check_defs`, `check_attr_test`, `check_attr_value`, `make_canonical`: validators and normalizers for attribute expressions.
- `fill_attr`, `expand_delays`, `make_length_attrs`, `make_automaton_attrs`: passes that synthesize or populate attribute values.
- `optimize_attrs`, `simplify_test_exp`, `simplify_cond`, `evaluate_eq_attr`: expression optimizers that reduce recursive attribute lookups and fold conditions per instruction code.
- `write_attr_get`, `write_attr_case`, `write_attr_set`, `write_test_expr`, `write_eligible_delay`, `write_const_num_delay_slots`, `write_length_unit_log`: code-emission routines.
- `main`: orchestration over read, validate, transform, optimize, and emit phases.

Generated/runtime-facing APIs visible in this source include:

- `get_attr_<name>(rtx_insn *)` for normal per-insn attributes.
- `get_attr_<name>(void)` for constant attributes.
- `eligible_for_delay`, `eligible_for_annul_true`, `eligible_for_annul_false`.
- `const_num_delay_slots`.
- `length_unit_log`.
- `internal_dfa_insn_code`, `insn_default_latency`, and optionally tune-specific variants such as `internal_dfa_insn_code_<cpu>` and `insn_default_latency_<cpu>`.
- `init_sched_attrs` when automaton attributes are tune-dispatched.

## Control Flow

`main` drives the generator in a strict pipeline:

1. Parse command-line output paths via `handle_arg`, initialize MD reading with `init_rtx_reader_args_cb`, and open the three output files with a shared generated header.
2. Initialize obstacks and canonical booleans (`true_rtx`, `false_rtx`), then canonical strings for special attribute names like `alternative`, `length`, and delay internals.
3. Stream through machine-description records with `read_md_rtx`, dispatching to `gen_insn`, `gen_attr`, `gen_delay`, `gen_insn_reserv`, or `gen_bypass`.
4. Synthesize a fallback `DEFINE_ASM_ATTRIBUTES` if the MD omitted one.
5. Lower `DEFINE_DELAY` constructs into synthetic internal attributes via `expand_delays`.
6. Build `insn_alternatives` and `insn_n_alternatives` lookup arrays from the collected instruction definitions.
7. Lower scheduler automaton data via `make_automaton_attrs`.
8. Validate and canonicalize attribute-setting forms in instruction records with `check_defs`, then revalidate each attribute default value.
9. Populate every non-constant attribute with per-instruction value buckets using `fill_attr`.
10. If a `length` attribute exists, derive four internal length-related attributes with `make_length_attrs`.
11. Run `optimize_attrs`, which topologically orders attributes, builds per-insn attribute/value stacks, simplifies `COND` expressions for each insn code, and replaces expensive generic values with cheaper instruction-specific ones when worthwhile.
12. Emit normal attribute getters into one of the three output files depending on name prefix.
13. Emit delay eligibility functions, constant-delay-slot helpers, and `length_unit_log`.
14. Close the output files and exit.

Inside the optimization and emission path, a few control-flow patterns matter:

- Validation first rewrites surface MD forms like `SET_ATTR` and `SET_ATTR_ALTERNATIVE` into canonical `SET` / `COND` trees.
- Canonicalization rewrites `IF_THEN_ELSE` into `COND`, replaces `"*"` with defaults, and interns strings/values.
- Simplification is instruction-sensitive: `simplify_test_exp` can replace `(eq_attr "x" "y")` with the exact boolean condition under which the insn receives that value, avoiding recursive generated getter calls.
- Length handling is split by address sensitivity: `substitute_address` detects expressions involving `MATCH_DUP` or `PC` and uses different transformers to derive default, minimum, variable, and current-length attributes.
- Emission is structured around the most common value of each attribute: `write_attr_get` emits a `switch (recog_memoized (insn))`, assigns explicit cases for non-common values, and uses the most frequent value as the `default`.

## Dependencies

Direct compile-time dependencies from includes show that this generator sits inside GCC’s MD-reader and RTL infrastructure:

- Core GCC infrastructure: `bconfig.h`, `system.h`, `coretypes.h`, `tm.h`, `errors.h`.
- RTL and code generation support: `rtl.h`, `obstack.h`, `gensupport.h`.
- Machine-description parsing: `read-md.h`.
- Pattern matching for bypass globbing: `fnmatch.h`.

The generated code written by `write_header` depends on many backend runtime headers, including:

- `backend.h`, `predict.h`, `tree.h`, `rtl.h`, `alias.h`, `options.h`, `varasm.h`, `stor-layout.h`, `calls.h`, `insn-attr.h`, `memmodel.h`, `tm_p.h`, `insn-config.h`, `recog.h`, `regs.h`, `real.h`, `output.h`, `toplev.h`, `flags.h`, `emit-rtl.h`.

The file also relies on MD reader services through `rtx_reader_ptr`, notably:

- `copy_md_ptr_loc` for source-pointer tracking.
- `lookup_enum_type` for `DEFINE_ENUM_ATTR`.
- `fprint_c_condition` for replaying embedded C conditions into generated code.

## Integration Points

This generator integrates at several layers of the GCC build and backend pipeline:

- It consumes machine-description constructs such as `DEFINE_ATTR`, `DEFINE_ENUM_ATTR`, `DEFINE_INSN`, `DEFINE_PEEPHOLE`, `DEFINE_ASM_ATTRIBUTES`, `DEFINE_DELAY`, `DEFINE_INSN_RESERVATION`, and `DEFINE_BYPASS`.
- It emits three generated source files selected by `-A`, `-D`, and `-L` arguments. Name prefixes route functions into the correct destination:
  - `*internal_dfa_insn_code...` goes to the DFA output.
  - `*insn_default_latency...` goes to the latency output.
  - everything else goes to the general attribute output.
- Generated getters depend on backend runtime helpers such as `recog_memoized`, `extract_insn_cached`, `extract_constrain_insn_cached`, `asm_noperands`, `fatal_insn_not_found`, and address helpers like `insn_current_reference_address`.
- Length-related internals feed branch shortening and final length queries, matching the file header’s description of `shorten_branches` and `get_attr_length`.
- Delay-slot internals feed delay-slot scheduling logic through the emitted `eligible_for_*` functions and `const_num_delay_slots`.
- Automaton internals feed `insn-automata.cc` and scheduler setup through `internal_dfa_insn_code`, `insn_default_latency`, `*bypass_p`, and optional `init_sched_attrs`.

## Risks

Several implementation risks are visible from the source:

- Simplification can recurse indefinitely if machine descriptions encode circular attribute dependencies. The file explicitly notes that such loops will manifest here during generation rather than later at compile time.
- Correctness depends heavily on pointer-canonicalized strings. Many fast paths compare attribute/value names by pointer identity rather than content; violating canonicalization assumptions would produce subtle miscompilations.
- Alternative-mask logic uses a fixed `uint64_t` `alternative_mask`, so targets with extremely many alternatives would be structurally constrained by that representation.
- Many fatal paths are generator-time only (`fatal`, `fatal_at`, `gcc_unreachable`), meaning malformed MD input fails hard rather than degrading gracefully.
- `attr_printf` uses a fixed stack buffer and `vsprintf`, guarded only by an assert on the caller-provided length estimate. A wrong length estimate in future edits would become a safety bug in the generator.
- Cached-attribute emission in `write_test_expr` depends on nuanced control-flow flags (`FLG_AFTER`, `FLG_INSIDE`, `FLG_OUTSIDE_AND`) to decide when a cached value is definitely initialized. Changes in that logic are high-risk because they affect generated C correctness.
- Length and delay lowering both depend on precise address-use detection from `walk_attr_value`; missing an address-sensitive form would make branch shortening or slot computations unsound.

## Test/Build Signals

This file itself exposes several practical build and validation signals:

- The output split into attribute, DFA, and latency files is an explicit build-scaling optimization documented in comments as a response to historical GCC parallel-build and memory problems.
- The program exits with `FATAL_EXIT_CODE` if MD parsing or validation raises `have_error`, so a successful generator run is the primary validation signal.
- The generated files all begin with a shared header from `write_header`, indicating they are intended to compile as normal GCC backend sources with `IN_TARGET_CODE`.
- `open_outfile` and `fclose` failures are fatal, so write-path correctness is part of the build contract.
- Numerous internal assertions (`gcc_assert`, `gcc_unreachable`) act as generator-time consistency checks for attribute topology, enum lookup, bypass lowering, alternative masks, and output routing.
- There are no standalone unit tests or self-check functions in this file; validation is embedded in the generator pipeline and in whether the generated backend sources compile and function correctly downstream.
