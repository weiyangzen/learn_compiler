# Research: sources/bpf-next/drivers/media/cec/platform/seco/seco-cec.h

Source group: `group-002100-51e890370f96`
Grouped report: `Docs/researches/groups/group-002100-51e890370f96_research.md`

## `sources/bpf-next/drivers/media/cec/platform/seco/seco-cec.h`
- Purpose: register, SMBus, firmware, and status definitions for the SECO microcontroller protocol.
- Important symbols: fixed SMBus base/I/O registers (`BRA_SMB_BASE_ADDR`, `HSTS`, `HCNT`, etc.), microcontroller register addresses (`SECOCEC_*`), enable/status bits, IR decode masks, max logical addresses.
- Integration role: shared hardware ABI for `seco-cec.c`.
- Risks/study notes: `SECOCEC_STATUS_REG_1_IR_PASSTHR` is referenced but only `SECOCEC_ENABLE_REG_1_IR_PASSTHROUGH` is defined; visible snippet suggests a naming typo in the macro alias.
