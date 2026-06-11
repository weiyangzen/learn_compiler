# Research: sources/bpf-next/tools/testing/nvdimm/Kbuild

Source group: `group-004572-1041eb3f8ad3`
Grouped report: `Docs/researches/groups/group-004572-1041eb3f8ad3_research.md`

## `sources/bpf-next/tools/testing/nvdimm/Kbuild`
- Purpose: kernel build recipe for NVDIMM test modules and wrapped symbol interposition.
- Important symbols/configuration: many `ldflags-y += --wrap=...` directives redirect MMIO/resource/ACPI helpers to test wrappers; object selection is gated by `CONFIG_LIBNVDIMM`, `CONFIG_ACPI_NFIT`, `CONFIG_DAX`, `CONFIG_DEV_DAX`, etc.
- Dependencies: pulls production objects from `drivers/nvdimm`, `drivers/acpi/nfit`, and `drivers/dax` while layering test objects like `pmem_test.o`, `device_dax_test.o`, `config_check.o`.
- Integration role: builds hybrid modules that link real subsystem code against test shims from this directory, enabling controlled unit/integration testing in-module.
- Risks: correctness depends on linker `--wrap` coverage matching all external side effects; config skew can silently drop modules or change test surface.
- Study notes: this is the ABI/tooling pivot of the NVDIMM subset; the wrapper list tells you exactly which kernel interfaces are being virtualized.
