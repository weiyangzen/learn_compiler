# Research: sources/bpf-next/drivers/hwmon/sch56xx-common.c

Source group: `group-001896-f0098f779770`
Grouped report: `Docs/researches/groups/group-001896-f0098f779770_research.md`

## `sources/bpf-next/drivers/hwmon/sch56xx-common.c`
- Purpose: shared infrastructure for SCH56xx-family drivers: Super-I/O discovery, virtual-register mailbox transport, regmap adapter, and watchdog support.
- Important symbols: `sch56xx_send_cmd()` implements the EC mailbox protocol with busy and lazy polling; `devm_regmap_init_sch56xx()` wraps mailbox access in a regmap bus; watchdog helpers manipulate preset/control/output-enable virtual registers and expose a Linux watchdog device.
- Dependencies/config: raw port I/O, ACPI resource conflict checks, regmap, watchdog core, platform-device creation.
- Integration role: module init scans Super-I/O addresses `0x4e/0x2e`, identifies SCH5627 or SCH5636, and instantiates the matching platform device used by per-chip drivers.
- Risks/study notes: transport timing and mailbox state clearing are subtle; `devm_regmap_init_sch56xx()` checks `config->reg_bits != 16 && config->val_bits != 8`, which is a permissive condition and may deserve scrutiny; watchdog “stop” only disables reset output, not the underlying counter.
