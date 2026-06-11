# Research: sources/bpf-next/drivers/parisc/eisa_eeprom.c

Source group: `group-002942-83378366cc42`
Grouped report: `Docs/researches/groups/group-002942-83378366cc42_research.md`

## `sources/bpf-next/drivers/parisc/eisa_eeprom.c`
- Purpose: miscdevice exposing the EISA EEPROM contents through a read-only character device.
- Important symbols/config: `eisa_eeprom_read()` reads bytes from `eisa_eeprom_addr`; `eisa_eeprom_llseek()` bounds seeking to `HPEE_MAX_LENGTH`; `eisa_eeprom_open()` rejects write mode; `eisa_eeprom_init()` registers misc device `eisa_eeprom` if the EEPROM MMIO pointer exists.
- Dependencies: global `eisa_eeprom_addr` established by `eisa.c`, miscdevice framework, raw MMIO byte reads, user copy helpers.
- Integration role: optional user/kernel inspection hook for the same EEPROM data used internally by the enumerator.
- Risks: no locking around EEPROM access, though reads are simple; it depends entirely on earlier bus probe state and silently stays absent if no EISA EEPROM was mapped.
- Study notes: a very small wrapper file; the key dependency is the shared global from `eisa.c`.
