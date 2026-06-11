# Research: sources/bpf-next/drivers/net/wireless/intersil/p54/eeprom.h

Source group: `group-002823-179c04333f3c`
Grouped report: `Docs/researches/groups/group-002823-179c04333f3c_research.md`

## `sources/bpf-next/drivers/net/wireless/intersil/p54/eeprom.h`
Purpose: EEPROM/PDA on-wire structure and constant definitions for Prism54. Important symbols: `pda_entry`, `eeprom_pda_wrap`, calibration structs, custom-wrapper format, and many `PDR_*` codes plus synth capability bitfields like `PDR_SYNTH_FRONTEND_*`. Integration role: ABI header shared by EEPROM parser and any code constructing/interpreting PDA records. Risks/study notes: all structs are packed external formats; parser correctness depends on these exact layouts and code values.
