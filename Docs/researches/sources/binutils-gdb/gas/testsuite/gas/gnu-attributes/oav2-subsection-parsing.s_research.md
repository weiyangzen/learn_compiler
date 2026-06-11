# Research: sources/binutils-gdb/gas/testsuite/gas/gnu-attributes/oav2-subsection-parsing.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/gnu-attributes/oav2-subsection-parsing.s`
Purpose: positive parser coverage for subsection declaration forms using literals, identifiers, symbols, and omitted parameters when reopening existing subsections. Symbols/config: constants `ATTR_TYPE_*` and `SUBSEC_*`; subsections `foo_01`..`foo_10`. Dependencies/integration: checks canonicalization of `required/optional` and `uleb128/ntbs`. Risks/study: this is declaration-state coverage rather than attribute-value coverage.
