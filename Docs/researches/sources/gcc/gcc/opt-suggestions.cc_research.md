# Research: sources/gcc/gcc/opt-suggestions.cc

## Purpose
Implements driver-side option suggestion and completion support. It proposes likely fixes for misspelled options and powers `--completion=` output for shell completion.

## Important APIs/data structures
- `option_proposer` methods: destructor, `suggest_option`, `get_completions`, `suggest_completion`, `build_option_suggestions`.
- `m_option_suggestions`: lazily built `auto_string_vec` cache of candidate spellings without leading dashes.
- External helpers/data: `find_closest_string`, `add_misspelling_candidates`, `cl_options`, `cl_enums`, `sanitizer_opts`, and `targetm_common.get_valid_option_values`.

## Control flow
Both suggestion and completion paths lazily populate the candidate cache once. `build_option_suggestions` iterates over every `cl_option`, expands enum-valued options by appending each valid enum argument, asks the target for dynamic target-option values when appropriate, and special-cases `-fsanitize=`/`-fsanitize-recover=` because they accept comma-separated sets. Completion strips a leading dash from the prefix, performs prefix filtering over the cached candidates, and re-adds `-` to emitted results.

## Dependencies
- Generated option tables in `opts.h`.
- `spellcheck.h` for nearest-string matching.
- Common-target hooks for dynamic option values.
- Sanitizer option metadata.

## Integration points
Used by the GCC driver when handling unrecognized options and by the `--completion=` path intended for shell integration. It sits directly on top of generated option metadata, so option-table changes automatically affect suggestions.

## Risks
- Cache contents are global to the proposer instance and prefix-sensitive only for dynamic target option enumeration; stale assumptions could matter if target state changes mid-process.
- Completion quality depends on how thoroughly options are expanded, especially multi-valued or dynamically validated target options.
- Misspelling distance heuristics can still pick semantically poor matches.

## Test/build signals
Strong local signal: selftests verify valid full completions, parameter completion forms, partial matches, and garbage inputs. Build-time compatibility also depends on generated option tables matching expected enum/flag structure.
