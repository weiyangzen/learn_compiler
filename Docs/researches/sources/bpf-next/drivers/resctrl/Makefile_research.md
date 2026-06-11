# Research: sources/bpf-next/drivers/resctrl/Makefile

Source group: `group-003138-880ae9e01c4a`
Grouped report: `Docs/researches/groups/group-003138-880ae9e01c4a_research.md`

## `sources/bpf-next/drivers/resctrl/Makefile`
- Purpose: build rules for the MPAM driver.
- Important symbols/config: `mpam.o` is composed from `mpam_devices.o` and optionally `mpam_resctrl.o` when `CONFIG_ARM64_MPAM_RESCTRL_FS` is set. `CONFIG_ARM64_MPAM_DRIVER_DEBUG` adds `-DDEBUG`.
- Integration role: keeps the resctrl bridge optional while packaging everything as one module/object family.
- Risks/study notes: no special tooling here; the main point is that `mpam_resctrl.c` is compiled conditionally even though common headers expose stubs for the disabled case.
