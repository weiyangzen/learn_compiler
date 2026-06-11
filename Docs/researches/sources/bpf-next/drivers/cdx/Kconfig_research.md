# Research: sources/bpf-next/drivers/cdx/Kconfig

Source group: `group-001081-23f76bf31dbd`
Grouped report: `Docs/researches/groups/group-001081-23f76bf31dbd_research.md`

## `sources/bpf-next/drivers/cdx/Kconfig`
- Purpose: top-level Kconfig entry for the CDX bus subsystem.
- Important configuration: `CONFIG_CDX_BUS` is `bool`, depends on `(OF && ARM64) || COMPILE_TEST`, and includes subordinate controller options via `source "drivers/cdx/controller/Kconfig"`.
- Dependencies: device tree and ARM64 are the real target environment; `COMPILE_TEST` allows non-target build coverage.
- Integration role: enables the generic CDX bus code and optionally controller/MSI pieces built by the adjacent Makefiles.
- Risks: `bool` means no modular bus core option here; controller availability is split into a nested menu, so enabling only the bus core is possible.
- Study notes: read together with `drivers/cdx/Makefile` and controller Kconfig to see what code is built for `CONFIG_CDX_BUS` vs `CONFIG_CDX_CONTROLLER`.
