# Research: sources/bpf-next/include/linux/mmc/slot-gpio.h

Source group: `group-003787-b120cf0863d3`
Grouped report: `Docs/researches/groups/group-003787-b120cf0863d3_research.md`

## `sources/bpf-next/include/linux/mmc/slot-gpio.h`
- Purpose: generic GPIO-backed card-detect/write-protect helper API for MMC hosts.
- Important symbols/config:
  - Read helpers: `mmc_gpio_get_ro()`, `mmc_gpio_get_cd()`.
  - Setup/control helpers: `mmc_gpio_set_cd_irq()`, `mmc_gpiod_request_cd()`, `mmc_gpiod_request_ro()`, `mmc_gpiod_set_cd_config()`, `mmc_gpio_set_cd_wake()`, `mmc_gpiod_request_cd_irq()`.
  - Capability checks: `mmc_host_can_gpio_cd()`, `mmc_host_can_gpio_ro()`.
- Dependencies/integration:
  - Used by host drivers that outsource card-detect/write-protect signaling to GPIOs instead of controller-native hardware.
- Risks:
  - Debounce, active-level override, IRQ wake, and config mismatches directly affect hotplug correctness.
- Study notes:
  - Thin abstraction header; implementation behavior lives elsewhere.
