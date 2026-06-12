# Research: sources/gcc/gcc/gcc-attribute-urlifier.cc

## Purpose
`gcc-attribute-urlifier.cc` implements `attribute_urlifier`, a diagnostic helper that maps quoted GCC attribute names to documentation URL suffixes, including target-specific attribute pages when the active target exposes a documentation name.

## Important APIs/data structures
- `attribute_urlifier` stores `m_target_docs_name` and implements the `urlifier` virtual `get_url_for_quoted_text`.
- `attr_url_entry` models one mapping with `m_name`, `m_url_suffix`, `m_target_docs_name`, and cached `m_name_len`.
- `attr-urls.def` supplies the generated attribute URL tables and `attr_url_tables` metadata included directly into the translation unit.
- `label_text` is used as the non-owning/borrowed return type for URL suffixes prior to full URL construction via `make_doc_url`.

## Control flow
- The default constructor binds `m_target_docs_name` to `targetm.documentation_name`; the alternate constructor allows selftests to inject a target documentation name explicitly.
- `get_url_for_quoted_text` calls `get_url_suffix_for_quoted_text`, then concatenates the suffix with `DOCUMENTATION_ROOT_URL` through `make_doc_url`.
- `get_url_suffix_for_quoted_text(const char *, size_t)` first truncates the quoted text at the first non-identifier character so strings like `access(read_write, 2, 3)` are normalized to `access`.
- It performs a two-stage lookup: first search for an exact target-specific match when `m_target_docs_name` is set, then fall back to generic entries whose target name is empty.
- `find_attr_url_entry` performs linear scans through one table and then all tables. The code assumes the tables are small enough that a linear search is acceptable.
- Under `CHECKING_P`, selftests validate generic mappings, parsing/truncation behavior, and target-specific fallback for attributes like `interrupt`.

## Dependencies
- Pretty-printing and URLifier interfaces: `pretty-print.h`, `pretty-print-urlifier.h`, `gcc-urlifier.h`.
- GCC option/diagnostic context headers: `opts.h`, `options.h`, `diagnostic.h`.
- Target hooks through `target.h`, specifically `targetm.documentation_name`.
- Selftest infrastructure via `selftest.h`.

## Integration points
- Used by `auto_urlify_attributes` in `gcc-urlifier.h` to temporarily override the global diagnostic URLifier so quoted attribute names become clickable documentation links.
- Consumes generated attribute mapping data from `attr-urls.def`, tying it to GCC’s diagnostics and target hook metadata.
- Shares URL construction logic with the generic GCC URLifier through `make_doc_url`.

## Risks
- Lookup is linear across generated tables; if `attr-urls.def` grows substantially, diagnostics could pay more overhead per quoted attribute match.
- Target-specific resolution depends on `targetm.documentation_name` matching table entries exactly; mismatches silently fall back to generic documentation.
- The identifier-character truncation is intentionally simplistic, so unusual attribute spellings or future syntax variations may fail to link.

## Test/build signals
- `CHECKING_P` selftests exercise generic, target-specific, and normalization behavior.
- The presence and correctness of `attr-urls.def` is a build-time signal; this file expects the generated tables and metadata symbols to exist.
- Successful runtime behavior is visible as documentation URLs attached to quoted attribute names in GCC diagnostics.
