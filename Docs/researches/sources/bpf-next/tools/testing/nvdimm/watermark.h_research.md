# Research: sources/bpf-next/tools/testing/nvdimm/watermark.h

Source group: `group-004572-1041eb3f8ad3`
Grouped report: `Docs/researches/groups/group-004572-1041eb3f8ad3_research.md`

## `sources/bpf-next/tools/testing/nvdimm/watermark.h`
- Purpose: declares watermark test entrypoints and defines a macro to emit exported mock functions.
- Important symbols: function declarations like `pmem_test()` and macro `nfit_test_watermark(x)`.
- Dependencies: kernel logging/export infrastructure.
- Integration role: ensures test modules can call known exported symbols and verify they came from the mocked test objects.
- Risks: macro-generated functions are simple but depend on consistent naming conventions (`x##_test`).
- Study notes: these watermarks are mostly for linkage sanity, not behavioral testing.
