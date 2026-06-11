# Research: sources/bpf-next/drivers/watchdog/exar_wdt.c

Source group: `group-003513-9ddff3a593c5`
Grouped report: `Docs/researches/groups/group-003513-9ddff3a593c5_research.md`

## `sources/bpf-next/drivers/watchdog/exar_wdt.c`
- Purpose: Exar/MaxLinear XR28V38x watchdog driver that first scans Super I/O configuration ports for supported UART/watchdog chips, then spawns platform devices for each discovered watchdog runtime port.
- Key symbols/config: detection helpers `exar_detect()`, runtime I/O registers `WDT_CTRL`/`WDT_VAL`, timeout units seconds vs minutes, module params `timeout`, `nowayout`, platform-private `struct wdt_priv`.
- Dependencies/integration: Super I/O config access via enter keys and ports `0x2e/0x4e`; runtime watchdog uses I/O resource registered through `platform_device_register_resndata`; probe configures default WDT behavior and registers a watchdog device.
- Risks/study notes: discovery is unusual: module init scans hardware, creates child platform devices, then probes them; `set_timeout()` re-arms hardware if `watchdog_hw_running()`; stop uses a deliberate two-value sequence to avoid accidental “double write arms watchdog” semantics.
