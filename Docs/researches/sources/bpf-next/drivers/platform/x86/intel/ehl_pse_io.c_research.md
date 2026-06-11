# Research: sources/bpf-next/drivers/platform/x86/intel/ehl_pse_io.c

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/ehl_pse_io.c`
- Purpose: PCI enumerator for Elkhart Lake PSE GPIO/Timed I/O, creating auxiliary devices for child feature drivers.
- Important symbols: `ehl_pse_io_dev_create()` slices BAR0 into 4 KiB windows, assigns MSI vectors, uses `__devm_auxiliary_device_create()`.
- Dependencies/integration: PCI MSI, auxiliary bus, external header `linux/ehl_pse_io_aux.h` for shared names/data struct.
- Risks/study notes: expects exactly two IRQ vectors and fixed BAR layout; failure after first child creation leaves devm to clean up.
