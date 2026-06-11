# Research: sources/bpf-next/drivers/gpu/drm/xe/regs/xe_gsc_regs.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_gsc_regs.h`
Defines GSC/HECI MMIO base addresses and status/control registers. Important symbols are the per-platform HECI base constants, `HECI_H_CSR`, `HECI_FWSTS*`, `HECI_H_GS1`, and `GSCI_TIMER_STATUS`; it depends on `<linux/compiler.h>`, `<linux/types.h>`, and `xe_reg_defs.h`. Integration role is GSC firmware bring-up, proxy status, and reset tracking; study notes: comments explicitly warn that FWSTS meanings differ between HECI1 and HECI2.
