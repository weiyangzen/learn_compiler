# Research: sources/bpf-next/drivers/nvmem/rave-sp-eeprom.c

Source group: `group-002939-02b4062927b4`
Grouped report: `Docs/researches/groups/group-002939-02b4062927b4_research.md`

## `sources/bpf-next/drivers/nvmem/rave-sp-eeprom.c`
RAVE SP EEPROM NVMEM provider that translates arbitrary byte reads/writes into 32-byte page transactions over `rave_sp_exec()`. Key pieces are `rave_sp_eeprom_io()`, `rave_sp_eeprom_page_access()`, and `rave_sp_eeprom_access()`, plus DT `reg = <addr size>` and optional `zii,eeprom-name`; it integrates as a platform child of the parent `rave_sp` MFD and chooses 4-byte vs 5-byte command headers based on `size > SZ_8K`. Risks/study notes: partial writes do read-modify-write per page, mutex serializes access, and the `do { ... } while (residue)` loop means a zero-length request would still execute one page path.
