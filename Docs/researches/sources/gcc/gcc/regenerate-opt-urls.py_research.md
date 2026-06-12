# Research: sources/gcc/gcc/regenerate-opt-urls.py

## Purpose
`regenerate-opt-urls.py` regenerates `.opt.urls` companion files across the GCC source tree by correlating option definitions from `.opt` files with anchors discovered in generated GCC HTML option indexes. Its output gives each option definition a documentation URL when the match is unambiguous.

## Important APIs/Data Structures
- Normalization helpers:
  - `canonicalize_option_name`
  - `canonicalize_url_suffix`
- `Index`: stores parsed option-index data as `language -> option name -> set(url_suffixes)`.
  - `add_entry`
  - `get_languages`
  - `get_url_suffixes`
  - `parse_option_index`
  - `parse_html_line_option_index`
- `OptFile`: parses `.opt` files into `records`, preserving multi-line record groupings.
- Target filtering:
  - `TARGET_SPECIFIC_PAGES`
  - `target_specific`
  - `filter_urlsuffixes_for_optfile`
- Output/driver:
  - `write_url_file`
  - `PER_LANGUAGE_OPTION_INDEXES`
  - `main(args)`
- Embedded test classes:
  - `TestParsingIndex`
  - `TestFiltering`

## Control Flow
Normal execution starts in `main`. It builds a single `Index`, parses several generated option indexes (`gcc`, `gdc`, `gfortran`, `ga68`) with language tags from `PER_LANGUAGE_OPTION_INDEXES`, then recursively walks `src_gcc_dir`. Every `.opt` file becomes an `OptFile`, and the script writes a sibling `<name>.opt.urls` file beside it.

HTML parsing is line-oriented. `parse_html_line_option_index` normalizes escape sequences, extracts anchor/code pairs with a regex, adds the implicit leading dash, canonicalizes negated `-Wno-`/`-fno-` names to their positive lookup form, prefixes the directory name into the URL suffix, and stores the result in the per-language index. Deduplication uses `canonicalize_url_suffix` so equivalent positive/negative anchors or numbered duplicates collapse where possible.

`OptFile` groups non-comment/non-blank lines into logical option records similar to `opt-gather.awk`. `write_url_file` then iterates those records, derives the option name from the first line, gathers all matching URL suffixes across languages, filters target-specific anchors to the correct backend subtree, and emits either `UrlSuffix(...)` / `LangUrlSuffix_<lang>(...)` directives or explanatory `; skipping ...` comments when matches are ambiguous or disappear after filtering.

## Dependencies
- Standard Python libraries: `argparse`, `os`, `pathlib`, `sys`, `re`, `unittest`, plus unused or secondary imports such as `json` and `pprint`.
- Generated documentation from `make html`, specifically `Option-Index.html` files for multiple front ends.
- Source-tree layout containing `.opt` files under GCC and target backend subdirectories.

## Integration Points
- Bridges documentation output and option-definition sources by producing `.opt.urls` files colocated with `.opt` inputs.
- Encodes backend knowledge through `TARGET_SPECIFIC_PAGES`, allowing the same option name to map differently depending on target subdirectory.
- Supports language-specific documentation through `LangUrlSuffix_<lang>` directives, matching the language records used by `.opt` processing.
- Its generated files become source-controlled or build-consumed artifacts, so deterministic output matters.

## Risks
- Like the attribute script, parsing relies on regex matches against line-oriented generated HTML; documentation format changes can reduce coverage silently.
- Ambiguous matches are not resolved heuristically; the script writes skip comments instead, which is safe but leaves gaps in generated URL coverage.
- `TARGET_SPECIFIC_PAGES` is a manual mapping and can drift from actual backend docs organization.
- Canonicalization intentionally merges positive/negative forms and strips numeric suffixes for deduplication, which can hide genuinely distinct anchors if documentation conventions change.
- Recursive tree walking rewrites every `.opt.urls` file, so misuse against the wrong tree can cause wide output churn.

## Test/Build Signals
- `--unit-test` runs parsing and target-filtering tests, including real-index expectations for representative options like `-fmodulo-sched`, `-O`, `-Wframe-larger-than=`, and duplicated `-march`.
- Successful normal execution should regenerate `.opt.urls` files next to every `.opt` file without exceptions.
- High-signal outputs include absence of unexpected duplicate-skip comments and stable diffs when docs have not materially changed.

