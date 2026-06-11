# Research: sources/bpf-next/drivers/rtc/rtc-rs5c313.c

Source group: `group-003147-7365bf9c4ab5`
Grouped report: `Docs/researches/groups/group-003147-7365bf9c4ab5_research.md`

## `sources/bpf-next/drivers/rtc/rtc-rs5c313.c`
- Purpose: RTC driver for Ricoh `RS5C313`, implemented as a platform driver with board-specific bit-banged serial access; on visible code paths it is effectively SH LANDISK-specific.
- Important symbols/config: `RS5C313_CNTREG_*` and address constants define the nibble-wide register protocol; `rs5c313_read_reg()` / `write_reg()` build the serial transactions on top of LANDISK GPIO-like raw registers.
- Dependencies: raw MMIO/bit-banging, `CONFIG_SH_LANDISK` port helpers, RTC core, platform device.
- Integration role: `probe()` initializes the serial port pins, checks the XSTP bit, resets the chip to `2000-01-01` if invalid, and registers the RTC device.
- Risks: portability is extremely limited in visible code: the transport layer is compiled only for LANDISK-style hardware. Recovery logic rewrites the clock on oscillator-stop, which is safe operationally but destroys prior time state.
- Study notes: this is a good example of a driver where transport dominates the implementation: nearly all logic is about serializing 4-bit register accesses via GPIO-style toggling.
