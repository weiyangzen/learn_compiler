# Research: sources/bpf-next/drivers/misc/ibmasm/lowlevel.h

Source group: `group-002304-ef2de321089c`
Grouped report: `Docs/researches/groups/group-002304-ef2de321089c_research.md`

## `sources/bpf-next/drivers/misc/ibmasm/lowlevel.h`
- Purpose: hardware register definitions and inline MMIO helpers for the IBM ASM/Condor service processor.
- Important symbols/configuration: vendor/device IDs, mailbox ports, interrupt control/status masks, MFA accessors, and helpers to enable/disable SP/UART interrupts or translate MFAs into `struct i2o_message *`.
- Dependencies/integration: used by module bring-up, UART support, and low-level transport code.
- Risks/study notes: `get_mfa_outbound()` retries a fixed number of times reading the outbound queue port; all helpers are raw register manipulations with no higher-level error handling.
