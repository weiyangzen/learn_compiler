# Research: sources/bpf-next/drivers/gpu/drm/xe/regs/xe_eu_stall_regs.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_eu_stall_regs.h`
Defines MMIO registers for XeHPC EU-stall sampling/reporting. Key symbols are `XEHPC_EUSTALL_BASE*`, report read/write pointers, overflow bit, and control fields for MOCS/sample rate; it depends on `xe_reg_defs.h`. Integration role is performance/debug instrumentation; risk is limited but clearly architecture-specific to XeHPC.
