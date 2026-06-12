# Research: sources/gcc/gcc/options-urls-cc-gen.awk

## Purpose
`options-urls-cc-gen.awk` generates a C++ helper that maps option indices to documentation URL suffixes, including language-specific overrides. It is a narrow generator focused on diagnostic/documentation linking.

## Important APIs/data structures
- Input metadata comes from `opt-functions.awk` and `opt-read.awk`, especially `url_suffix(flags[i])`, `lang_url_suffix(flags[i], lang_name)`, `opt_enum(opts[i])`, and language arrays.
- Output is a single function: `const char *get_opt_url_suffix(int option_index, unsigned lang_mask)`.

## Control flow
- The script runs entirely in `END`.
- It emits includes, opens a `switch(option_index)`, merges duplicate option rows, skips aliases/ignored options, emits language-specific checks first, then emits the generic `UrlSuffix` fallback or `break`.
- Unmapped options return `nullptr`.

## Dependencies
- Depends on the parsed option-record machinery from the other AWK helpers.
- Generated code includes `opts.h`, `intl.h`, `insn-attr-common.h`, optional `header_name`, and extra includes.

## Integration points
- The generated function is the obvious runtime backend for diagnostic option-to-URL lookup, which is declared on the diagnostics side in `sources/gcc/gcc/opts-diagnostic.h`.
- Language masks emitted by `sources/gcc/gcc/opth-gen.awk` are part of the generated control flow.

## Risks
- Alias and ignored options intentionally do not get cases, so callers must pass canonical option ids.
- Duplicate option merging means inconsistent URL metadata across front ends would be resolved only by the merged final row set.
- The function returns suffixes, not full URLs, so higher-level URL policy must be correct elsewhere.

## Test/build signals
- Build signal is successful generation/compilation of the helper source.
- There are no local selftests; observable behavior is diagnostic URL generation at runtime.
