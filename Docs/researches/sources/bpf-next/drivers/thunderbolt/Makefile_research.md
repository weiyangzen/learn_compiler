# Research: sources/bpf-next/drivers/thunderbolt/Makefile

Source group: `group-003368-f77714e8f2b3`
Grouped report: `Docs/researches/groups/group-003368-f77714e8f2b3_research.md`

## `sources/bpf-next/drivers/thunderbolt/Makefile`
- Purpose: build composition for the Thunderbolt/USB4 driver stack.
- Important configuration: `obj-${CONFIG_USB4} := thunderbolt.o`; many core objects are always linked into `thunderbolt.o`, while `acpi.o`, `debugfs.o`, and `test.o` are conditional; separate `thunderbolt_dma_test.o` is built for `CONFIG_USB4_DMA_TEST`.
- Dependencies: Kconfig flags `CONFIG_USB4`, `CONFIG_ACPI`, `CONFIG_DEBUG_FS`, `CONFIG_USB4_KUNIT_TEST`, `CONFIG_USB4_DMA_TEST`.
- Integration role: shows architectural decomposition: NHI/control/path/tunnel/domain/USB4/retimer/quirks/CLx are peer modules within one driver.
- Risks: `ccflags-y := -I$(src)` means local include layout is assumed across all objects; test build disables structleak plugin specifically for `test.o`.
- Study notes: this list is a useful map of subsystem boundaries even without opening the rest of the driver.
