# Research: sources/bpf-next/fs/unicode/tests/utf8_kunit.c

Source group: `group-003681-2fdc2d5d398c`
Grouped report: `Docs/researches/groups/group-003681-2fdc2d5d398c_research.md`

## `sources/bpf-next/fs/unicode/tests/utf8_kunit.c`
Purpose: KUnit coverage for Unicode normalization, casefolding, comparison, and supported-version checks.

Important symbols/configuration:
- Test vectors:
  - `nfdi_test_data[]` for canonical decomposition / ordering.
  - `nfdicf_test_data[]` for casefolded normalization.
- Helpers wrap runtime APIs:
  - local `utf8len()` uses `utf8nlen(..., (size_t)-1)`
  - local `utf8cursor()` uses `utf8ncursor(..., (unsigned int)-1)`
- Test cases:
  - `check_utf8_nfdi()`
  - `check_utf8_nfdicf()`
  - `check_utf8_comparisons()`
  - `check_supported_versions()`
- Fixture:
  - `init_test_ucd()` loads `utf8_load(UTF8_LATEST)`
  - `exit_test_ucd()` unloads via `utf8_unload()`.

Dependencies:
- Public Unicode API in `<linux/unicode.h>`.
- Internal normalization declarations from `../utf8n.h`.
- Built only with `CONFIG_UNICODE_NORMALIZATION_KUNIT_TEST`.

Integration role:
- Verifies the runtime normalization stack against representative decompositions, canonical ordering, casefolding, and version-table behavior.

Risks:
- Tests are representative, not exhaustive; they do not cover invalid UTF-8 extensively or generator/runtime drift in uncommon codepoints.
- Supported-version expectations are hard-coded to visible table-era assumptions.

Study notes:
- Good companion to `utf8-core.c` and `utf8-norm.c` because it exercises the public API surface the rest of the kernel would call.
- The explicit byte vectors make normalization behavior easier to reason about than the generator code.
