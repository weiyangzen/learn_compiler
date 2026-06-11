# Research: sources/binutils-gdb/sim/m68hc11/dv-m68hc11eepr.c

Source group: `group-000627-2b83c34b00da`
Grouped report: `Docs/researches/groups/group-000627-2b83c34b00da_research.md`

## `sources/binutils-gdb/sim/m68hc11/dv-m68hc11eepr.c`
- Purpose: simulates the internal EEPROM device, including programming protocol via `PPROG`, persistent backing file storage, and reset-time mapping controlled by `CONFIG.EEON`.
- Important symbols/config: `struct m68hc11eepr`, `m6811eepr_memory_rw`, reset handler `m68hc11eepr_port_event`, I/O hooks for `M6811_PPROG` and `M6811_CONFIG`, state fields `eeprom_wmode`, `eeprom_waddr`, `eeprom_wbyte`, `eeprom_wcycle`.
- Dependencies: simulator memory/error APIs, host file I/O (`open/read/write`), CPU timing via `cpu_current_cycle`, and cross-file `config_desc`.
- Integration role: sits on both IO space and EEPROM memory space; reset from CPU decides whether the EEPROM memory range is attached at all, and writes persist to a host-side file.
- Risks: several conditionals appear copy/paste-fragile, notably `m68hc11_cpu->ios[M6811_PPROG] & M6811_PPROG` and `m68hc11_cpu->ios[M6811_BYTE] & M6811_ROW`, which mix register addresses/bit names in suspicious ways; file I/O assumes full reads/writes in one call; programming semantics are only partially guarded.
- Study notes: debugger/non-running writes bypass programming protocol and update EEPROM immediately; the last byte of the backing store is treated as the hidden next-reset `CONFIG` image.
