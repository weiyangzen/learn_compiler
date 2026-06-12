# Research: sources/bison/cfg.mk

## Purpose
`cfg.mk` is Bison's maintainer-focused make fragment that customizes the generic GNU `maint.mk` workflow. It defines regeneration behavior, documentation metadata, local syntax checks, release-announcement inputs, and per-project exceptions to global style rules.

## Important APIs/Data Structures
- `regen`: phony target that updates version metadata, rebuilds Bison, touches `src/parse-gram.y`, and rebuilds again so generated parser artifacts match the freshly built tool.
- Variables such as `manual_title`, `gendocs_options_`, `TESTSUITEFLAGS`, `url_dir_list`, `bootstrap-tools`, and `announcement_Cc_`: configuration hooks consumed by higher-level maintainer rules.
- Local syntax-check targets: `sc_prohibit_tab_based_indentation`, `sc_preprocessor_indentation`, and `sc_space_before_open_paren`.
- Regex and sed helpers such as `_sed_remove_comments`, `_space_before_paren_exempt`, and `exclude_file_name_regexp--sc_*` values built through `exclude`.

## Control Flow
- The file first defines the `regen` maintenance path for rebuilding generated parser sources with an up-to-date local Bison binary.
- It then overrides distribution-related behavior with `_is-dist-target` so maintainer checks do not unnecessarily trigger version rebuild churn.
- A middle section configures release and announcement inputs.
- The main operational logic is in custom `sc_*` syntax-check rules, which scan version-controlled files, preprocess or strip comments, and fail the maintainer build when style constraints are violated.
- The final section registers exceptions so inherited `maint.mk` checks skip files or directories where Bison intentionally diverges.

## Dependencies
- GNU `maint.mk` conventions and helper variables such as `$(_sc_search_regexp)` and `$(VC_LIST_EXCEPT)`.
- Standard shell tooling including `grep`, `sed`, `xargs`, and `touch`.
- Optional `cppi` for preprocessor indentation validation.
- Bison source layout details such as `src/parse-gram.y`, `doc/`, `tests/`, and `data/skeletons/`.

## Integration Points
- Feeds release engineering by supplying URLs, bootstrap tool requirements, and announcement metadata.
- Integrates with the maintainer test suite by propagating parallel `-j` flags into `TESTSUITEFLAGS`.
- Explicitly exempts generated parser files and skeletons from generic syntax rules that would otherwise conflict with generated or macro-heavy sources.
- Couples parser regeneration to the checked-in grammar and generated parser sources.

## Risks
- The custom regex and sed pipelines are fragile: changes in code style or comment syntax can create false positives or false negatives.
- The exception list can silently go stale as files move or new generated artifacts appear.
- `regen` depends on the local build being healthy twice in a row; failures in the first rebuild can leave versioned generated files out of sync.
- Some checks are optional and degrade to warnings or skips when tools like `cppi` are missing.

## Test/Build Signals
- `make regen` is the strongest signal that parser regeneration and version stamping are wired correctly.
- `maintainer-check*`, `syntax-check`, and `distcheck` consume most of the rules in this file.
- Skipped checks or noisy failures around `space_before_open_paren` and preprocessor indentation indicate drift between Bison's coding patterns and the inherited maintainer policy.
