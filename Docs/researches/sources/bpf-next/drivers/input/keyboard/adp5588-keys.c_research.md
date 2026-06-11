# Research: sources/bpf-next/drivers/input/keyboard/adp5588-keys.c

Source group: `group-002017-656efd325c30`
Grouped report: `Docs/researches/groups/group-002017-656efd325c30_research.md`

## `sources/bpf-next/drivers/input/keyboard/adp5588-keys.c`
- Purpose: combined I2C keypad and GPIO-expander driver for ADP5588/ADP5587.
- Important symbols: `struct adp5588_kpad` carries keypad, GPIO, IRQ, and unlock state; `adp5588_fw_parse()` handles matrix and unlock-key properties; `adp5588_report_events()` decodes queued key/GPI events; `adp5588_gpio_add()` exposes unused pins as a gpiochip with optional nested IRQ support.
- Configuration/protocol: firmware may describe keypad rows/cols, `"adi,unlock-keys"`, `"autorepeat"`, optional reset GPIO, and optional interrupt-controller role. Early silicon gets a delayed-readout workaround based on `DEV_ID` revision. Key events come from `KEY_EVENTA..J`, GPIO/keypad muxing from `KP_GPIO*`.
- Dependencies/integration: I2C SMBus byte data, input matrix helpers, GPIO subsystem, nested GPIO IRQs, regulator/reset GPIO support, and threaded IRQ handling.
- Risks: this is a stateful mixed-function driver with several sharp edges. Visible issues include `adp5588_gpio_set_config()` using `kpad->pull_dis[bank] &= bit` in the pull-up-enable path, which looks like a bad bit-clear operation, and `kpad->delay` being assigned with `msecs_to_jiffies()` but later used as milliseconds in `ktime_add_ms()`.
- Study notes: read it in three passes: keypad parsing/setup, GPIO export/IRQ plumbing, then runtime event handling. It is both an input driver and a GPIO/IRQ provider.
