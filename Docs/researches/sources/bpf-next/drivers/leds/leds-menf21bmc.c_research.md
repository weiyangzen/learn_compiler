# Research: sources/bpf-next/drivers/leds/leds-menf21bmc.c

Source group: `group-002066-f3d3e271288d`
Grouped report: `Docs/researches/groups/group-002066-f3d3e271288d_research.md`

## `sources/bpf-next/drivers/leds/leds-menf21bmc.c`
- Purpose: platform LED driver for four board-management-controller LEDs on MEN 14F021P00.
- Important symbols/config: static global `leds[]` table with fixed names and bit positions, `BMC_CMD_LED_GET_SET`.
- Core behavior: `menf21bmc_led_set()` reads the shared LED byte over SMBus, sets/clears one bit, and writes it back under a global mutex.
- Integration role: platform child of an I2C device; probe binds all four static LED instances to the parent I2C client.
- Dependencies: SMBus byte data operations, LED core, platform bus.
- Risks/study notes: uses a static global LED array and global mutex, so multiple instances would alias shared state; write result is ignored.
