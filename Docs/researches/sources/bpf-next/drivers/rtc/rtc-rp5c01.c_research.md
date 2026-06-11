# Research: sources/bpf-next/drivers/rtc/rtc-rp5c01.c

Source group: `group-003147-7365bf9c4ab5`
Grouped report: `Docs/researches/groups/group-003147-7365bf9c4ab5_research.md`

## `sources/bpf-next/drivers/rtc/rtc-rp5c01.c`
- Purpose: platform RTC + NVRAM driver for Ricoh `RP5C01`, using mode-switched nibble registers and exposing RAM through Linux NVMEM.
- Important symbols/config: mode values `MODE00/MODE01/RAM_BLOCK10/RAM_BLOCK11` determine whether registers represent time, alarm metadata, or RAM; `rp5c01_lock()` / `rp5c01_unlock()` serialize mode switching.
- Dependencies: MMIO, RTC core, NVMEM framework, platform device.
- Integration role: `probe()` maps the register file, allocates the RTC, registers NVMEM using the two 13-nibble RAM banks, and registers read/set time ops.
- Risks: the hardware only stores a two-digit year, so the driver uses a `<=69 => +100` heuristic for centuries. NVRAM access depends on careful mode switching under a spinlock; any unsynchronized external access would corrupt reads/writes.
- Study notes: the NVRAM mapping is unusual: each stored byte is split into high nibble in RAM block 10 and low nibble in RAM block 11, mirroring AmigaOS conventions.
