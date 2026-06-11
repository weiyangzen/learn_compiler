# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/system_local.h

Source group: `group-003332-3c7be102bf8b`
Grouped report: `Docs/researches/groups/group-003332-3c7be102bf8b_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/system_local.h`
Purpose: declarations for the address-base arrays/constants defined in `system_local.c`, plus `GP_FIFO_BASE`. It also conditionally enables `HRT_USE_VIR_ADDRS` for custom hosts.

Integration role: public include for modules that need symbolic hardware base addresses. Study note: this header is thin, but because the arrays are global and index by enums, it inherits the enum-stability requirement from `system_global.h`.
