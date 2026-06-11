# Research: sources/bpf-next/drivers/regulator/rtmv20-regulator.c

Source group: `group-003131-79f524567970`
Grouped report: `Docs/researches/groups/group-003131-79f524567970_research.md`

## `sources/bpf-next/drivers/regulator/rtmv20-regulator.c`
- Purpose: Richtek RTMV20 laser/LED current-switch regulator driver with many device-property-programmed timing/current parameters and IRQ fault reporting.
- Important symbols/configuration: exported regulator is `rtmv20,lsw` of `REGULATOR_CURRENT` type; current limit is set through `RTMV20_REG_LDCTRL1`. `rtmv20_properties_init()` is the main board-configuration path, mapping many `"richtek,*"` properties into 8- or 16-bit registers, including pulse timing, FSIN settings, ES current, LBP level, and polarity flags.
- Dependencies/integration: requires an `"enable"` GPIO to bring hardware up for I2C access, uses regcache to keep the chip powered down until the regulator is explicitly enabled, and registers a threaded IRQ for OTP/OCP/failure events.
- Risks: property initialization writes a wide set of hardware behavior knobs before regulator registration; bad DT values can materially change signaling behavior. Suspend/resume only manipulate IRQ wake state, not regulator state.
- Study notes: after initial property programming the driver immediately powers the chip down and switches regcache to cache-only, so later enable must successfully sync the cached configuration.
