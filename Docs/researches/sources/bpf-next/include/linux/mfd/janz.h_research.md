# Research: sources/bpf-next/include/linux/mfd/janz.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/janz.h`
Purpose: small common header for Janz MODULbus devices. Important symbols: `struct janz_platform_data` carrying the module number and `struct janz_cmodio_onboard_regs`, a byte-oriented view of PLX bridge onboard registers for interrupt enable/disable, reset strobes, EEPROM access, and module-number readback. Dependencies/integration: used by low-level platform/MFD code mapping the bridge registers directly. Risks/study notes: the register struct encodes read-vs-write meaning on the same byte offsets, so access direction matters semantically. There is no explicit packing attribute, so this relies on the natural `u8` layout being contiguous.
