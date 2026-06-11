# Research: sources/bpf-next/tools/testing/nvdimm/test/nfit_test.h

Source group: `group-004572-1041eb3f8ad3`
Grouped report: `Docs/researches/groups/group-004572-1041eb3f8ad3_research.md`

## `sources/bpf-next/tools/testing/nvdimm/test/nfit_test.h`
- Purpose: shared ABI/header for NVDIMM test wrappers, synthetic command payloads, and resource descriptors.
- Important symbols: `struct nfit_test_resource`, `struct nfit_test_request`, custom command structs like `nd_cmd_translate_spa`, ARS injection structs, Intel SMART / firmware structs, wrapper function prototypes, `nfit_test_setup()/teardown()`, `get_nfit_res()`.
- Dependencies: ACPI, list, UUID, IO/resource, spinlock headers.
- Integration role: formalizes the contract between wrapper code (`iomap.c`) and synthetic bus implementations (`nfit.c`, `ndtest.c`), and exposes test-only DSM/ARS command numbers.
- Risks: packed structs define binary interfaces used in command buffers; any layout drift would break command emulation.
- Study notes: the custom command-number defines and packed payload structs are the clearest map of the emulated bus-DSM API surface.
