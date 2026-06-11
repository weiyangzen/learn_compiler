# Research: sources/bpf-next/drivers/platform/wmi/Makefile

Source group: `group-003078-3f3d703010e1`
Grouped report: `Docs/researches/groups/group-003078-3f3d703010e1_research.md`

## `sources/bpf-next/drivers/platform/wmi/Makefile`
- Purpose: build plumbing for the WMI core and its tests.
- Important entries: `wmi-y := core.o marshalling.o string.o`; `obj-$(CONFIG_ACPI_WMI) += wmi.o`; tests subtree always descended into via `obj-y += tests/`.
- Integration role: combines core bus/ABI code with marshalling/string helpers into the `wmi` object.
- Risks: none in behavior; the always-enter-tests pattern still relies on per-test Kconfig to decide whether test objects are built.
- Study notes: use this with the test `Makefile` to understand what is production code vs KUnit-only export surface.
