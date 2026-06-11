# Research: sources/bpf-next/drivers/media/i2c/ccs/ccs-reg-access.h

Source group: `group-002132-967440d3089d`
Grouped report: `Docs/researches/groups/group-002132-967440d3089d_research.md`

## `sources/bpf-next/drivers/media/i2c/ccs/ccs-reg-access.h`
- Small public wrapper around the register-access implementation.
- Exposes the typed accessors `ccs_read_addr*()`, `ccs_write_addr()`, `ccs_write_data_regs()`, and `ccs_reg_conv()`, plus the `ccs_read()` / `ccs_write()` convenience macros that map symbolic names to `CCS_R_*` macros.
- Dependencies: includes `ccs-regs.h` for register definitions and widths; used broadly by `ccs-core.c`, quirks, and any code that needs symbolic register access.
- Integration role: this is the narrow I/O API surface for the rest of the driver tree.
- Risks/study notes: the include guard is named `SMIAPP_REGS_H`, which is semantically odd for this file and increases collision risk if similarly named guards exist elsewhere.
