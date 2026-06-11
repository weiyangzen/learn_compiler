# Research: sources/bpf-next/crypto/cast_common.c

Source group: `group-000970-ab7d76703d5e`
Grouped report: `Docs/researches/groups/group-000970-ab7d76703d5e_research.md`

## `sources/bpf-next/crypto/cast_common.c`
- Provides the shared visible lookup tables `cast_s1` through `cast_s4` used by both CAST5 and CAST6 implementations. The file is data-only aside from module metadata and `EXPORT_SYMBOL_GPL()` declarations.
- Integration is purely as a common table object to avoid duplication across CAST implementations. Risks/study notes: no control flow here, but ABI-wise these exported tables are link-time dependencies for the CAST generic modules.
