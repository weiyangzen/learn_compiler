# Research: sources/bpf-next/drivers/fpga/Makefile

Source group: `group-001301-c6092ad3f847`
Grouped report: `Docs/researches/groups/group-001301-c6092ad3f847_research.md`

## `sources/bpf-next/drivers/fpga/Makefile`
- Purpose: build manifest for the FPGA subsystem objects.
- Important symbols: maps `CONFIG_*` symbols to objects, including single-file drivers and composite DFL objects via `dfl-fme-objs` and `dfl-afu-objs`.
- Dependencies/integration: mirrors `Kconfig`; `obj-$(CONFIG_FPGA)` builds core manager, bridge, region, DFL, vendor managers, and `tests/` for `CONFIG_FPGA_KUNIT_TESTS`.
- Study notes: useful as a subsystem map; DFL FME and AFU functionality is split across multiple compilation units linked into `dfl-fme.o` and `dfl-afu.o`.
- Risks: build composition hides feature boundaries unless read with `Kconfig` and the per-file `*_id_table` / `*_ops` registrations.
