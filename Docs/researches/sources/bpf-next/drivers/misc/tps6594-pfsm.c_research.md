# Research: sources/bpf-next/drivers/misc/tps6594-pfsm.c

Source group: `group-002311-34176466022f`
Grouped report: `Docs/researches/groups/group-002311-34176466022f_research.md`

## `sources/bpf-next/drivers/misc/tps6594-pfsm.c`
- Purpose: misc-device interface for PMIC PFSM control and direct register access on TPS6594-family devices.
- Important symbols: `struct tps6594_pfsm`, misc fops, ioctl handler `tps6594_pfsm_ioctl()`, retention-trigger helper `tps6594_pfsm_configure_ret_trig()`, raw register read/write bounded by `TPS6594_PMIC_MAX_POS`.
- Core flow: probe grabs the parent regmap/chip ID, names a misc device like `pfsm-<chip>-0x<addr>`, requests all named IRQ resources, and registers the misc device. Userspace can then read/write PMIC pages 0-1 or issue PFSM ioctls from `linux/tps6594_pfsm.h`.
- Dependencies: parent TPS6594 MFD, regmap, miscdevice, ioctl ABI header, platform IRQ resources.
- Integration role: this is the userspace control surface for PMIC state transitions such as standby, LP standby, update-program, active/MCU-only/retention states.
- Risks: raw file writes expose direct regmap writes across the first 0x200 bytes with no privilege-specific filtering beyond device permissions; ioctl behavior varies by chip family and relies on caller-supplied `pmic_state_opt`.
- Study notes: split analysis into two interfaces: raw register file semantics (`read`/`write`) and higher-level PFSM policy (`ioctl`). The ioctl switch encodes most device-family differences.
