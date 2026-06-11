# Research: sources/bpf-next/drivers/input/touchscreen/cy8ctma140.c

Source group: `group-002033-ddc1debfa24d`
Grouped report: `Docs/researches/groups/group-002033-ddc1debfa24d_research.md`

## `sources/bpf-next/drivers/input/touchscreen/cy8ctma140.c`
- Purpose: I2C multitouch driver for Cypress CY8CTMA140/TMA140, handling up to 4 tracked fingers from fixed-format packets.
- Important symbols: `cy8ctma140_report()` decodes contacts at hard-coded offsets and uses firmware-supplied contact IDs for MT slots; `cy8ctma140_irq_thread()` performs a 2-message transfer from command `CY8CTMA140_GET_FINGERS`; `cy8ctma140_init()` queries basic FW info.
- Configuration/dependencies: depends on I2C, `touchscreen_parse_properties()`, MT slot support, and two regulators named `vcpin` and `vdd`; compatible string is `"cypress,cy8ctma140"`.
- Integration role: `probe()` powers the controller, installs a devm power-off action, requests threaded IRQ, initializes firmware, then registers an MT input device.
- Risks/study notes: `prev_fingers/prev_f1id/prev_f2id` are currently unused; packet layout is hard-coded rather than descriptor-driven; button/touchkey bytes are explicitly unhandled even though comments note some hardware uses them.
