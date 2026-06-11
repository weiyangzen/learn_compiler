# Research: sources/bpf-next/drivers/platform/cznic/Kconfig

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/cznic/Kconfig`
- Purpose: Kconfig menu for CZ.NIC platform drivers, centered on the Turris Omnia MCU and optional feature slices.
- Important symbols/config: `TURRIS_OMNIA_MCU` core depends on I2C and Armada 38x or `COMPILE_TEST`; optional bools enable GPIO, sys-off/wakeup, watchdog, TRNG, and keyctl signing; `TURRIS_SIGNING_KEY` is a hidden helper symbol selected by keyctl support.
- Dependencies/config: feature symbols encode subsystem dependencies (`GPIOLIB`, `RTC_CLASS`, `WATCHDOG`, `KEYS`, `HW_RANDOM`).
- Integration role: compile-time feature matrix reflected directly in the `#ifdef` structure of the source.
- Risks: several optional features default `y`, so enabling the core tends to pull in a broad slice of functionality.
- Study notes: the Kconfig help text closely matches the public ABIs implemented by later files.
