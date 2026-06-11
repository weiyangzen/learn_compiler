# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/aarch64/build-attributes.s

Source group: `group-000163-de7e0d212698`
Grouped report: `Docs/researches/groups/group-000163-de7e0d212698_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/aarch64/build-attributes.s`
Purpose: assembler testcase for AArch64 AEABI build attributes and subsections. It exercises required/optional subsections, ULEB128 vs NTBS payloads, repeated subsection names, and both named and numeric attribute tags.

Important symbols/configuration: `.aeabi_subsection` declarations such as `aeabi_pauthabi`, `aeabi_feature_and_bits`, and custom `foo_*`; attributes like `Tag_PAuth_Schema`, `Tag_Feature_BTI`, `Tag_Feature_GCS`. It depends on assembler support for AArch64 build-attribute directives.

Integration role: validates assembler/object writer emission and likely objdump/readelf decoding/merging of build attributes across repeated subsections. Repeated `foo_1`/`foo_2` blocks specifically probe ordering/aggregation behavior.

Risks/study notes: no code flow, but this is format-sensitive; small directive semantic changes would alter exact emitted metadata and break golden-output tests.
