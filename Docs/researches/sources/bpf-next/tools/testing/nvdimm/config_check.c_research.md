# Research: sources/bpf-next/tools/testing/nvdimm/config_check.c

Source group: `group-004572-1041eb3f8ad3`
Grouped report: `Docs/researches/groups/group-004572-1041eb3f8ad3_research.md`

## `sources/bpf-next/tools/testing/nvdimm/config_check.c`
- Purpose: compile-time sanity check that required NVDIMM-related configs are built as modules.
- Important symbols: single `check()` function with `BUILD_BUG_ON(!IS_MODULE(...))` assertions; ACPI NFIT check is conditional on `IS_ENABLED(CONFIG_ACPI_NFIT)`.
- Dependencies: `linux/bug.h` and Kconfig symbols.
- Integration role: prevents loading/running tests in incompatible configurations where wrapped modular linkage would not work.
- Risks: fails at build time rather than runtime; deliberately strict about module-vs-built-in form.
- Study notes: this file is included into multiple module objects, so the same config contract is enforced across test targets.
