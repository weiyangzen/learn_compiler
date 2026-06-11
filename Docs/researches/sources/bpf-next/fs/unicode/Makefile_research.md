# Research: sources/bpf-next/fs/unicode/Makefile

Source group: `group-003681-2fdc2d5d398c`
Grouped report: `Docs/researches/groups/group-003681-2fdc2d5d398c_research.md`

## `sources/bpf-next/fs/unicode/Makefile`
Purpose: Build rules for the Unicode normalization runtime, generated data table, host generator, and KUnit tests.

Important symbols/configuration:
- `obj-y += unicode.o` when `CONFIG_UNICODE` is set to built-in or module.
- `obj-$(CONFIG_UNICODE) += utf8data.o` builds the generated/shipped data blob as a separate object/module piece.
- `obj-$(CONFIG_UNICODE_NORMALIZATION_KUNIT_TEST) += tests/utf8_kunit.o`.
- `unicode-y := utf8-norm.o utf8-core.o` defines the main composite object.
- `REGENERATE_UTF8DATA=1` switches from copying `utf8data.c_shipped` to generating `utf8data.c` via host tool `mkutf8data`.

Dependencies:
- Host program `mkutf8data`.
- Unicode Character Database text files when regeneration is enabled.

Integration role:
- Separates stable runtime code from the large generated table and optional tests.

Risks:
- Regeneration depends on a specific set of UCD files being present and named as expected.
- The checked-in shipped table is the default source of truth in normal builds; generator changes do nothing unless regeneration is explicitly requested.

Study notes:
- The build is intentionally two-stage: small runtime plus externally generated big data blob.
- Useful path to study after this file: `mkutf8data.c` then `utf8-core.c`’s dynamic table loading.
