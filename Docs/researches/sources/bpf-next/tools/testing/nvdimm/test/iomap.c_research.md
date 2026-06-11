# Research: sources/bpf-next/tools/testing/nvdimm/test/iomap.c

Source group: `group-004572-1041eb3f8ad3`
Grouped report: `Docs/researches/groups/group-004572-1041eb3f8ad3_research.md`

## `sources/bpf-next/tools/testing/nvdimm/test/iomap.c`
- Purpose: wrapper/interposition layer for mapping, unmapping, resource reservation, and ACPI evaluation against synthetic NVDIMM test resources.
- Important symbols: `nfit_test_setup()/teardown()`, `get_nfit_res()`, `__wrap_*` functions for `ioremap`, `memremap`, `devm_memremap_pages`, region request/release, `acpi_evaluate_object`, and `acpi_evaluate_dsm`.
- Dependencies: `nfit_test.h`, RCU lists, devres, resource management, ACPI, memory-mapping APIs.
- Integration role: this is the runtime counterpart to Kbuild `--wrap=` flags; it routes accesses hitting test-owned resource ranges into in-memory buffers instead of real platform resources.
- Risks: resource bookkeeping is manual and stateful; wrapper correctness depends on `get_nfit_res()` range matching; some wrappers treat addresses as either resource starts or buffer pointers, so aliasing mistakes would be subtle.
- Study notes: `devm_memremap_pages()` handling is more involved because it must emulate `dev_pagemap` lifetime and refcount teardown, not just raw pointer substitution.
