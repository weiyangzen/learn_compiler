# Research: sources/bpf-next/drivers/media/i2c/ccs/ccs-regs.h

Source group: `group-002132-967440d3089d`
Grouped report: `Docs/researches/groups/group-002132-967440d3089d_research.md`

## `sources/bpf-next/drivers/media/i2c/ccs/ccs-regs.h`
- Generated register-map header for the CCS/SMIA sensor protocol. It defines CCI-width-tagged register addresses, bit fields, enums, array limits, and some private metadata bits.
- Important symbols: `CCS_R_*` register macros; `CCS_FL_FLOAT_IREAL` and `CCS_FL_IREAL` piggyback on `CCI_REG_PRIVATE_SHIFT` to mark registers that need numeric conversion; `CCS_BUILD_BUG` verifies those private bits fit inside the CCI private mask.
- Dependencies: consumed everywhere in the driver, and referenced indirectly by `ccs-limits.c` and the `ccs_read()` / `ccs_write()` helper macros.
- Integration role: this header is effectively the driver’s hardware ABI. Capability discovery, streaming setup, control programming, PHY handling, NVM transfer, and flash/PDAF support all key off these constants.
- The file is machine-generated and encodes both address width and semantic masks; callers must preserve the full macro value, not strip the private conversion flags accidentally.
- Risks/study notes: because conversion flags are packed into the register constant itself, any code that compares or stores raw register IDs must understand `CCI_REG_PRIVATE_MASK` and `CCS_REG_ADDR(reg)`.
