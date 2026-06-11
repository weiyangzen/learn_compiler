# Research: sources/bpf-next/arch/mips/rb532/devices.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/rb532/devices.c`
- Purpose: RB532 platform-device registration for Ethernet, CF, NAND, LEDs, watchdog, UART, and the button device, plus latch control for board glue logic.
- Key symbols: exported `set_latch_u5()` / `get_latch_u5()`, platform resources/devices for `korina`, `pata-rb532-cf`, NAND (`nand0_info`), `rb532-led`, `rc32434_wdt`, `serial8250`, `rb532-button`, and `plat_setup_devices()`.
- Dependencies/integration: reads hardware base/size values from board control registers, maps device controller 3 into `dev3.base`, registers a GPIO software node used by NAND/button property tables, and parses `kmac=` under `CONFIG_NET`.
- Risks/study notes: `rb532_devs[]` is `{ korina, cf_slot0, rb532_led, rb532_uart, rb532_wdt }`, but the CF-disable path writes `rb532_devs[2] = NULL` while the comment says “disable cf_slot0”; visible code would null the LED entry, not CF. Error unwinding is also partial: lookup tables, software nodes, and already-registered devices are not cleaned up on later failures.
