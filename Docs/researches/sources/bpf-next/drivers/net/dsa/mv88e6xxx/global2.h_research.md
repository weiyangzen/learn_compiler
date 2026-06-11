# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/global2.h

Source group: `group-002371-8917afd17c1a`
Grouped report: `Docs/researches/groups/group-002371-8917afd17c1a_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/global2.h`
- Purpose: register map and exported interface for Global2 features.
- Important symbols: macros describe interrupt bits, management controls, trunk/PVT/EEPROM/AVB/SMI/Watchdog/Misc layouts; prototypes expose the reusable helpers and declare chip-family-specific watchdog, AVB, and GPIO op tables.
- Integration: shared by Global2 implementation, AVB/PTP support, LEDs, PCS code, and devlink.
- Risks and study notes: this header is a key reference for lane/register ABI differences between 6352/6390/6393x families; many users rely on empty-mask conventions such as “MODE_45 is 0”.
