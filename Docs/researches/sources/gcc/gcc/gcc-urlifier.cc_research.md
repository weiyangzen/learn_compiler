# Research: sources/gcc/gcc/gcc-urlifier.cc

## Purpose
`gcc-urlifier.cc` implements automatic generation of documentation links for quoted text in GCC diagnostics. It covers hard-coded pragma names, command-line options, and RAII management for swapping the active diagnostic URLifier.

## Important APIs/data structures
- `make_doc_url` constructs a full URL by concatenating `DOCUMENTATION_ROOT_URL` with a documentation suffix.
- The internal class `gcc_urlifier : public urlifier` implements `get_url_for_quoted_text`, `get_url_suffix_for_quoted_text`, and `get_url_suffix_for_option`.
- `doc_urls[]` is the hard-coded sorted mapping table built from `gcc-urlifier.def`.
- `auto_override_urlifier` is an RAII helper that pushes a borrowed URLifier into `global_dc` on construction and pops it on destruction.

## Control flow
- `make_gcc_urlifier` returns a heap-owned `gcc_urlifier` configured with a language mask.
- `gcc_urlifier::get_url_for_quoted_text` queries a suffix and, if found, builds a full documentation URL.
- `get_url_suffix_for_quoted_text` first checks whether the quoted text starts with `-`; if so it tries option-specific lookup. Otherwise it binary-searches the sorted `doc_urls[]` table for an exact quoted-text match.
- `get_url_suffix_for_option` normalizes option spellings for `find_opt`: it remaps prefixes like `-Wno-` or `-fno-` using `get_option_prefix_remapping`, materializes a temporary NUL-terminated string, resolves the option index with `find_opt`, and then asks `get_option_url_suffix` for the documentation anchor.
- `auto_override_urlifier` manipulates the global diagnostic context stack, making URLification behavior scoped to a C++ object lifetime.
- Under `CHECKING_P`, selftests verify that `doc_urls[]` stays sorted, every table entry is findable, and option remapping works for examples like `-fpack-struct` and `-fno-inline`.

## Dependencies
- GCC pretty-print and URLifier interfaces: `pretty-print.h`, `pretty-print-urlifier.h`, `gcc-urlifier.h`.
- Option metadata and diagnostic support: `opts.h`, `options.h`, `diagnostic.h`.
- Selftest infrastructure through `selftest.h`.

## Integration points
- Used by GCC diagnostics to attach hyperlinks to quoted pragmas and options.
- Shares the public interface in `gcc-urlifier.h` with `attribute_urlifier`, allowing diagnostic code to choose between general GCC links and attribute-specific links.
- Depends on GCC’s generated option tables (`find_opt`, `N_OPTS`, `get_option_url_suffix`) and the global diagnostic context (`global_dc`).

## Risks
- The binary search assumes `gcc-urlifier.def` remains sorted; unsorted entries would silently break lookups until the selftest catches them in checking builds.
- Option remapping requires the prefix normalization helpers to stay aligned with the option table semantics; drift there would cause missed or wrong links.
- Because the RAII override uses borrowed URLifiers, lifetime errors outside this file could leave `global_dc` with a dangling reference.

## Test/build signals
- `CHECKING_P` selftests explicitly validate sortedness, exact string lookup, and option remapping.
- A successful build requires the generated option-table helpers and `DOCUMENTATION_ROOT_URL` to be present.
- Runtime success appears as clickable documentation links in diagnostics for recognized quoted pragmas and options.
