# Research: sources/coccinelle/bundles/pcre2/pcre2-ocaml/lib/pcre2.mli

## Purpose
Declares the full public API for the PCRE2 OCaml binding, spanning pattern compilation, matching, extraction, substitution, splitting, configuration inspection, and low-level unsafe entrypoints.

## Important APIs/Data Structures
- Exceptions and error model: `error`, `Error`, `Backtrack`, `Regexp_or`.
- Flag machinery: `cflag`, `rflag`, `icflag`, `irflag`, plus conversion functions.
- Pattern metadata: `regexp`, `options`, `capturecount`, `names`, `firstcodeunit`, `lastcodeunit`.
- Compilation and matching: `regexp`, `regexp_or`, `pcre2_match`, `pcre2_dfa_match`, `exec`, `exec_all`, `next_match`, `pmatch`.
- Substring access: `substrings`, `get_substring`, `get_substrings`, named-substring accessors.
- Substitution and splitting families: `subst`, `replace*`, `qreplace*`, `substitute*`, `split`, `asplit`, `full_split`.
- Convenience and unsafe APIs: `foreach_line`, `foreach_file`, `unsafe_pcre2_match`, `make_ovector`, `unsafe_pcre2_dfa_match`.

## Control Flow
The interface organizes the library into layers: inspect library configuration, compile patterns, match them, extract captures, transform strings, or split input. High-level functions accept either precompiled regexps or ad hoc patterns, while low-level functions expose explicit offset/workspace buffers and callout hooks.

## Dependencies
The signature is anchored to the PCRE2 C engine and the OCaml runtime. Many comments encode semantics inherited directly from PCRE2, such as partial matches, DFA restart, callouts, and UTF-related failure modes.

## Integration Points
This is the central contract consumed by examples, OUnit tests, and PPX-generated code in the repository. It supports both ergonomic one-shot use and performance-oriented advanced use.

## Risks
The API surface is large and includes unsafe functions, so misuse risk is real. Semantics around flags, partial matches, workspaces, empty/default patterns, and substitution templates are subtle and heavily comment-driven.

## Test/Build Signals
The listed OUnit suites and PPX-generated tests exercise much of this interface, especially matching, splitting, substitution, multiline handling, and raw/full-split behavior. Build-time signature compatibility is also significant given the API breadth.
