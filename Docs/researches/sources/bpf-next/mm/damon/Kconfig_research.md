# Research: sources/bpf-next/mm/damon/Kconfig

Source group: `group-003995-03defbe6d5d1`
Grouped report: `Docs/researches/groups/group-003995-03defbe6d5d1_research.md`

## `sources/bpf-next/mm/damon/Kconfig`
- Purpose: Kconfig menu defining the DAMON framework, its operation backends, sysfs interface, tests, and optional modules.
- Important configuration: root `CONFIG_DAMON`; backends `DAMON_VADDR`, `DAMON_PADDR`; control plane `DAMON_SYSFS`; modules `DAMON_RECLAIM`, `DAMON_LRU_SORT`, `DAMON_STAT`; multiple KUnit toggles; `DAMON_STAT_ENABLED_DEFAULT`.
- Dependencies: DAMON generally requires explicit enablement; address-space backends depend on `MMU` and select `PAGE_IDLE_FLAG`; sysfs interface depends on `SYSFS`; modules depend on `DAMON_PADDR`.
- Integration role: determines which DAMON source files from `mm/damon/Makefile` are built and whether optional tests/interfaces exist.
- Risks: some defaults are auto-enabled off `DAMON`, so enabling the framework pulls in more than just `core.o`; module features require physical-address monitoring support, not just the core.
