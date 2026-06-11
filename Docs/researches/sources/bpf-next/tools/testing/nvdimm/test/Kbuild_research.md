# Research: sources/bpf-next/tools/testing/nvdimm/test/Kbuild

Source group: `group-004572-1041eb3f8ad3`
Grouped report: `Docs/researches/groups/group-004572-1041eb3f8ad3_research.md`

## `sources/bpf-next/tools/testing/nvdimm/test/Kbuild`
- Purpose: build recipe for the lower-level NFIT/ND test modules.
- Important symbols/configuration: `obj-m += nfit_test.o`, `obj-m += nfit_test_iomap.o`; if `CONFIG_ACPI_NFIT=m`, `nfit_test-y := nfit.o` and separate `ndtest.o`, otherwise `nfit_test-y := ndtest.o`.
- Dependencies: includes driver headers via `ccflags-y`.
- Integration role: selects whether the primary test module exercises ACPI-NFIT (`nfit.c`) or non-NFIT (`ndtest.c`) paths, and always builds the I/O/resource wrapper module (`iomap.c`).
- Risks: behavior changes materially with `CONFIG_ACPI_NFIT`; same module name can be backed by different source objects.
- Study notes: this conditional is central to understanding why both `nfit.c` and `ndtest.c` exist.
