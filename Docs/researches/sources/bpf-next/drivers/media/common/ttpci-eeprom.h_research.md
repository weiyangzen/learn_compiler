# Research: sources/bpf-next/drivers/media/common/ttpci-eeprom.h

Source group: `group-002102-1a89837a35bf`
Grouped report: `Docs/researches/groups/group-002102-1a89837a35bf_research.md`

## `sources/bpf-next/drivers/media/common/ttpci-eeprom.h`
- Minimal public header exposing MAC decode/parse helpers for the ttpci EEPROM format and importing the Linux I2C/types dependencies needed by callers.
- The main thing to notice is API surface stability: only two helpers are exported, and the prototype for `ttpci_eeprom_parse_mac()` contains a parameter-name typo (`propsed_mac`), which is harmless to C but signals old, lightly-maintained code.
