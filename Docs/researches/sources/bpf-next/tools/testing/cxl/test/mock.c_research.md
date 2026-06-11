# Research: sources/bpf-next/tools/testing/cxl/test/mock.c

Source group: `group-004569-eebda0898614`
Grouped report: `Docs/researches/groups/group-004569-eebda0898614_research.md`

## `sources/bpf-next/tools/testing/cxl/test/mock.c`
- Purpose: common wrapper/interposition layer routing selected ACPI/CXL calls to active mock ops.
- Important symbols: global SRCU-protected `mock` list, `register_cxl_mock_ops()`, `get_cxl_mock_ops()`, many `__wrap_*` functions matching `--wrap=` entries from Kbuild.
- Dependencies: `mock.h`, ACPI/CXL/NVDIMM APIs, linker wrapping configured in Kbuild.
- Integration role: runtime mux between real kernel behavior and test behavior based on whether the current object/device belongs to the mock topology.
- Risks: correctness depends on wrapper coverage and `is_mock_*` classification; missing `put_cxl_mock_ops()` or mis-scoped mock decisions would cause subtle cross-talk with real subsystems.
- Study notes: this is the indirection layer that makes the whole harness feasible without patching production driver sources directly.
