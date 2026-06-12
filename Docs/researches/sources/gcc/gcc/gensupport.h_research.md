# Research: sources/gcc/gcc/gensupport.h

## Purpose

`gensupport.h` is the public contract for GCC's machine-description support layer used by `gen*` programs. It exposes the reader entry points, predicate metadata, optab metadata, condition helpers, and pattern-analysis utilities implemented primarily in `gensupport.cc`.

## Important APIs/data structures

- `md_rtx_info`: the unit returned by `read_md_rtx`, bundling a processed top-level RTL definition, source location, and assigned index.
- `optab` enum and `optab_def`:
  - generated from `optabs.def`
  - describe optab names, pattern schemas, libcall metadata, forward and reverse `rtx_code` mappings, and kind classification
- `optab_pattern`: result shape for matching a concrete instruction name to an optab pattern, including mode fields and lexical sort key.
- Condition APIs:
  - `get_c_test`
  - `maybe_eval_c_test`
  - `add_c_test`
  - optional hash/traversal hooks when hashtab support is visible
- Predicate APIs and state:
  - `pred_data`
  - `first_predicate`
  - `lookup_predicate`
  - `add_predicate_code`
  - `add_predicate`
- Pattern-analysis APIs:
  - `pattern_stats`
  - `get_pattern_stats`
  - `compute_test_codes`
  - `get_emit_function`
  - `find_optab`
- Reader/stream APIs:
  - `init_rtx_reader_args_cb`
  - `init_rtx_reader_args`
  - `count_patterns`
  - `read_md_rtx`
  - `get_num_insn_codes`
- Shared globals:
  - `rtl_obstack`
  - `register_filters`
  - `insn_elision`
  - `compact_syntax`
  - `optabs[]`
  - `num_optabs`

## Control flow

The header itself contains no runtime control flow, but it defines the lifecycle expected by generator clients:

1. Initialize the reader with `init_rtx_reader_args[_cb]`.
2. Repeatedly consume processed definitions with `read_md_rtx`.
3. Query helper metadata as needed during generation:
   - conditions via `get_c_test` / `maybe_eval_c_test`
   - operand counts via `get_pattern_stats`
   - predicates via `lookup_predicate`
   - optab matches via `find_optab`
4. Respect `insn_elision` before initialization if the client wants all patterns rather than only reachable ones.

## Dependencies

- Includes `hash-set.h` and `read-md.h`, so consumers get `rtx`, `rtvec`, `rtx_reader`, and `file_location` types through the machine-description reader stack.
- Expands `optabs.def` directly inside the enum definition, so any build that includes this header depends on generated/backend optab declarations being available.
- Some declarations are conditional on `__HASHTAB_H__`, so clients that want condition-table hashing helpers need the hashtab API visible first.

## Integration points

- Included by generator binaries such as `gentarget-def.cc`.
- Establishes stable structure layouts and symbol names used across several code generators; changes propagate broadly through GCC's generated-backend build steps.
- The predicate and optab declarations act as cross-file glue between machine-description parsing, recognizer generation, and optab initialization generation.

## Risks

- The header couples multiple subsystems: condition folding, predicate inference, optab matching, and machine-description traversal. Signature or layout changes are high-impact across the generator toolchain.
- Because `optab` is generated in-place from `optabs.def`, enum ordering and `NUM_OPTABS` stability matter for consumers that serialize or sort by optab identifiers.
- Several exported globals imply global mutable state in the implementation; misuse by clients can lead to order-sensitive behavior.

## Test/build signals

- Build failures here are usually compile-time and broad, because many `gen*` programs include this header.
- The close coupling to `optabs.def` and `read-md.h` means stale generated files or parser API drift will surface quickly during GCC bootstrap or backend-generator rebuilds.
- Conditional exposure of hashtab helpers suggests the build should exercise both direct generator consumers and any code paths that traverse cached C-condition tables.
