# Research: sources/bpf-next/drivers/mfd/tps6594-core.c

Source group: `group-002296-93dc5b7ee173`
Grouped report: `Docs/researches/groups/group-002296-93dc5b7ee173_research.md`

## `sources/bpf-next/drivers/mfd/tps6594-core.c`
- Purpose: large shared core for LP8764, TPS65224, TPS652G1, TPS6593, and TPS6594, covering child-device topology, highly structured IRQ mapping, optional CRC enable sequencing across multi-PMIC setups, and power-off support.
- Important symbols/config: huge IRQ/resource tables for regulator/pinctrl/pfsm/esm/rtc/pwrbutton children; variant-specific `regmap_irq_chip`s; exported volatile tables `tps6594_volatile_table` and `tps65224_volatile_table`; CRC flow in `tps6594_enable_crc()`/`tps6594_set_crc_feature()`.
- Dependencies: regmap-irq, MFD core, OF, reboot/sys-off framework, completion API for CRC synchronization.
- Integration role: `tps6594_device_init()` is the central dispatcher: optionally enable CRC, force ACTIVE state, choose variant IRQ chip and child list, maybe add power-button/RTC children, and maybe register system-power-controller poweroff.
- Risks: shared static `regmap_irq_chip` structs are mutated per device (`irq_drv_data`, `name`), which is problematic if multiple instances probe concurrently; CRC synchronization assumes one primary notifies secondaries within a fixed timeout; variant selection changes child topology and interrupt register layout significantly.
- Study notes: separate the problem into three layers when reading: variant selection, IRQ description, and optional CRC feature enablement.
