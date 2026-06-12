# Research: sources/gcc/gcc/gensupport.cc

## Purpose

`gensupport.cc` is the shared machine-description front end for GCC's `gen*` programs. It reads `.md` files through `rtx_reader`, normalizes and expands higher-level directives such as `define_insn_and_split`, `define_cond_exec`, and `define_subst`, tracks source locations, computes predicate and pattern metadata, and then exposes a queue-driven stream of processed RTL definitions to downstream generators like `gentarget-def`, `genrecog`, and `genopinit`.

## Important APIs/data structures

- `queue_elem`: singly-linked wrapper around a top-level RTL definition, its source location, and an optional generated split companion. The file partitions input into queues for attrs, predicates, insns, conditional execution, substitutions, and "other" forms.
- `md_rtx_info`: filled by `read_md_rtx`; carries the processed top-level `rtx`, original file location, and a synthesized index in the shared insn-code space.
- `condition_table`: hash table of machine-description C conditions used by `get_c_test`, `maybe_eval_c_test`, `add_c_test`, and `traverse_c_tests`.
- Predicate model:
  - `pred_data`, `predicate_table`, `first_predicate`
  - `compute_test_codes`, `add_predicate_code`, `lookup_predicate`
  These routines turn `define_predicate` expressions into sets of admissible `rtx_code` values.
- Pattern metadata:
  - `pattern_stats`
  - `get_pattern_stats`
  - `record_insn_name` / `get_insn_name`
  These support generators that need operand counts, duplicate counts, or stable synthetic names.
- Optab support:
  - `optabs[]`, `num_optabs`
  - `find_optab`, `match_pattern`
  These connect machine-description pattern names to entries from `optabs.def`.
- Reader entry points:
  - `init_rtx_reader_args_cb`
  - `init_rtx_reader_args`
  - `read_md_rtx`
  - `count_patterns`

## Control flow

1. `init_rtx_reader_args_cb` initializes the condition table, predicate table, obstacks, sequence counters, and a custom `gen_reader`.
2. `gen_reader::handle_unknown_directive` treats unknown top-level directives as RTL and forwards each parsed node to `process_rtx`.
3. `process_rtx` classifies each top-level form:
   - direct queueing for attrs, constraints, predicates, and generic nodes
   - syntax normalization via `convert_syntax` for `define_insn`
   - synthetic split/rewrite generation for `define_insn_and_split` and `define_insn_and_rewrite`
   - early side effects such as `process_define_predicate` and register-filter registration
4. After the full input is read, `init_rtx_reader_args_cb` performs second-phase transformations:
   - duplicate attr checking
   - `process_define_cond_exec`
   - `process_define_subst`
   - `gen_mnemonic_attr`
5. Consumers then call `read_md_rtx`, which drains queues in a fixed order, elides provably false patterns when `insn_elision` is enabled, assigns sequence/index numbers, and returns one processed top-level definition at a time.
6. Helper subsystems remain available to later generators:
   - predicate code inference
   - operand statistics
   - optab pattern matching
   - condition lookup/evaluation

## Dependencies

- Parser and RTL infrastructure: `read-md.h`, `rtl.h`, `tm.h`, `coretypes.h`
- Diagnostics: `errors.h`
- Memory utilities: `obstack.h`, `vec.h`
- Generated data: `optabs.def`
- Consumers rely on globals exported by the companion header, especially `rtl_obstack`, `compact_syntax`, `optabs`, predicate tables, and condition APIs.

## Integration points

- `gentarget-def.cc` depends on `init_rtx_reader_args`, `read_md_rtx`, `get_pattern_stats`, `get_file_location`, and `maybe_eval_c_test`.
- Other generator programs use the same file for condition folding, predicate discovery, name recording, and queue-ordered machine-description traversal.
- Generated headers and source tables depend on the exact numbering behavior of `insn_sequence_num`, `split_sequence_num`, and `peephole2_sequence_num`.
- The file keeps a source-location map (`rtx_locs`) so downstream diagnostics can report errors against original `.md` locations rather than transformed nodes.

## Risks

- This file sits on the semantic boundary between raw `.md` syntax and every downstream generator. Queue ordering or transformation mistakes can silently change generated backend code.
- Pattern elision is global and condition-driven; incorrect `maybe_eval_c_test` results would drop valid patterns or retain invalid ones.
- Transformations like `define_insn_and_rewrite`, substitution expansion, and compact-syntax rewriting duplicate and mutate RTL trees. Bugs here can skew operand numbering, constraints, or output templates in ways later passes will assume are canonical.
- Many behaviors rely on shared globals (`condition_table`, predicate state, sequence counters, queue heads). Reentrancy is not a goal.

## Test/build signals

- This file is built into generator executables rather than the final compiler proper, so breakage usually appears during generated-file rebuilds.
- Diagnostics and internal assertions are dense: duplicate predicates, duplicate attrs, malformed predicable attributes, invalid rewrite conditions, and operand-count mismatches are caught early with `error_at`, `fatal_at`, or `gcc_unreachable`.
- The presence of helper APIs like `count_patterns`, `get_pattern_stats`, and predicate tables suggests downstream generator output stability depends on this module's deterministic traversal and numbering.
