# Research: sources/bpf-next/drivers/rapidio/Makefile

Source group: `group-003118-c44f191772e2`
Grouped report: `Docs/researches/groups/group-003118-c44f191772e2_research.md`

## `sources/bpf-next/drivers/rapidio/Makefile`
- Purpose: build wiring for the RapidIO core and optional subcomponents.
- Important symbols/config: core object `rapidio.o` is composed from `rio.o rio-access.o rio-driver.o rio-sysfs.o`; optional objects include `rio-scan.o` and `rio_cm.o`.
- Dependencies/integration: always descends into `switches/` and `devices/` when `CONFIG_RAPIDIO` is enabled; debug builds add `-DDEBUG` via `subdir-ccflags-$(CONFIG_RAPIDIO_DEBUG)`.
- Risks/study notes: `DEBUG` here affects many files’ macro-controlled logging paths, including user-visible module params in some drivers.
