# Research: sources/bpf-next/tools/testing/cxl/cxl_core_exports.c

Source group: `group-004569-eebda0898614`
Grouped report: `Docs/researches/groups/group-004569-eebda0898614_research.md`

## `sources/bpf-next/tools/testing/cxl/cxl_core_exports.c`
- Purpose: re-exports a CXL core symbol solely for use by tests.
- Important symbols: `EXPORT_SYMBOL_NS_GPL(cxl_num_decoders_committed, "CXL")`.
- Dependencies: `cxl.h` and the underlying symbol definition in linked core objects.
- Integration role: exposes otherwise unavailable helper needed by test-linked code such as decoder commit emulation.
- Risks: export surface changes can affect namespace hygiene and test linkage.
- Study notes: this file exists specifically to bridge production core internals into the test harness.
