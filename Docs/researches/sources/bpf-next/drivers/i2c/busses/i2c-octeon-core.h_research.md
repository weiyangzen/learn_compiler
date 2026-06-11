# Research: sources/bpf-next/drivers/i2c/busses/i2c-octeon-core.h

Source group: `group-001912-0a9284e75dfa`
Grouped report: `Docs/researches/groups/group-001912-0a9284e75dfa_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-octeon-core.h`
- Purpose: shared hardware contract for the Octeon driver family: opcode encodings, status codes, register offsets, recovery hooks, and the central `struct octeon_i2c`.
- Key symbols/config: `SW_TWSI_*` command fields, `STAT_*` hardware states, TWSI interrupt/mode bits, indirect CSR helpers (`octeon_i2c_reg_read/write`, `octeon_i2c_writeq_flush()`), and `octeon_i2c_recovery_info` declaration.
- Dependencies/integration/risk: included by both shared core and platform glue; assumes 64-bit raw CSR accesses and a PCI-based helper for `octeon_i2c_is_otx2()`. Important study note: much of the “register access” is indirect through `SW_TWSI`, so read/write helpers are part of the ABI, not convenience wrappers.
