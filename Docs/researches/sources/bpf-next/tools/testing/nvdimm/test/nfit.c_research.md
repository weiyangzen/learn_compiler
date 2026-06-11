# Research: sources/bpf-next/tools/testing/nvdimm/test/nfit.c

Source group: `group-004572-1041eb3f8ad3`
Grouped report: `Docs/researches/groups/group-004572-1041eb3f8ad3_research.md`

## `sources/bpf-next/tools/testing/nvdimm/test/nfit.c`
- Purpose: large ACPI NFIT test harness that synthesizes NFIT tables, DIMM/SPA/DCR resources, command handling, firmware/security/SMART/ARS behavior, hotplug notifications, and bus-level DSM responses.
- Important symbols: `struct nfit_test`, `nfit_test_ctl()` command multiplexer, per-command handlers for label access, ARS, SMART, Intel firmware update, security state, SPA translation, error injection, and activation; topology builders `nfit_test0_alloc/setup()` and `nfit_test1_alloc/setup()`; `nfit_ctl_test()` regression probe for `acpi_nfit_ctl()`.
- Dependencies: heavy use of ACPI NFIT/libnvdimm internals (`acpi_nfit_desc`, `nfit_mem`, `acpi_nfit_init`, `__acpi_nfit_notify`), `nfit_test.h`, `watermark.h`, `gen_pool`, workqueues, badrange tracking, and wrapped I/O infrastructure from `iomap.c`.
- Integration role: this is the core integration-test environment for ACPI-driven NVDIMM behavior, linking real subsystem code against synthetic tables, resources, and DSM results.
- Risks: very stateful and broad in scope; multiple global/static control planes (`instances[]`, `result`, `last_activate`, security arrays, fail-code arrays) can make ordering assumptions fragile; table construction is hand-packed and offset-based, so structure-size changes are dangerous.
- Study notes: `nfit_test0_setup()` is the most important study target because it manually encodes the NFIT topology and enabled command masks; `nfit_ctl_test()` is a focused ABI-compat regression test for `acpi_nfit_ctl()` buffer semantics.
