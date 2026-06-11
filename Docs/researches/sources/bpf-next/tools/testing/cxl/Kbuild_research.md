# Research: sources/bpf-next/tools/testing/cxl/Kbuild

Source group: `group-004569-eebda0898614`
Grouped report: `Docs/researches/groups/group-004569-eebda0898614_research.md`

## `sources/bpf-next/tools/testing/cxl/Kbuild`
- Purpose: top-level Kbuild for CXL test modules, including linker wrapping of core kernel symbols.
- Important symbols/configuration: many `ldflags-y += --wrap=...`, module aggregates `cxl_acpi`, `cxl_pmem`, `cxl_port`, `cxl_mem`, `cxl_core`, `dax_hmem`, `ccflags-y` includes plus `-D__mock=__weak` and `-DCXL_TEST_ENABLE=1`.
- Dependencies: production CXL and DAX source files under `drivers/`, config-conditional source lists, subordinate `test/` directory.
- Integration role: composes test modules by linking real driver objects with mock/test glue and symbol interposition.
- Risks: extremely sensitive to upstream symbol names and object composition; wrapper lists must match exported call sites exactly.
- Study notes: this is the key build-time mechanism enabling “real driver code under mocked dependencies” rather than standalone reimplementations.
