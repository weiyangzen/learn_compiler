# Research: sources/bpf-next/include/linux/mmc/sd.h

Source group: `group-003787-b120cf0863d3`
Grouped report: `Docs/researches/groups/group-003787-b120cf0863d3_research.md`

## `sources/bpf-next/include/linux/mmc/sd.h`
- Purpose: SD-card protocol constants for commands, OCR bits, switch modes, SCR versions, and erase/discard encodings.
- Important symbols/config:
  - SD command opcodes (`SD_SEND_RELATIVE_ADDR`, `SD_SEND_IF_COND`, `SD_SWITCH_VOLTAGE`, `SD_SWITCH`, app commands, extended register accesses).
  - OCR bits: `SD_OCR_S18R`, `SD_ROCR_S18A`, `SD_OCR_2T`, `SD_OCR_XPC`, `SD_OCR_CCS`.
  - SCR version constants, bus widths, switch modes/group/access values.
  - `SD_ERASE_ARG` and `SD_DISCARD_ARG`.
- Dependencies/integration:
  - Used by SD initialization, capability negotiation, voltage switching, and switch-function logic in MMC core/host drivers.
- Risks:
  - SD and MMC share opcode numbers with different semantics in places; mixing these constants with MMC ones is an integration hazard.
- Study notes:
  - This is the SD counterpart to `mmc/mmc.h`; keep the protocol families distinct.
