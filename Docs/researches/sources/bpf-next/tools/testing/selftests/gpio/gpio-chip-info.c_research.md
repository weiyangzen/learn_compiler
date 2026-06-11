# Research: sources/bpf-next/tools/testing/selftests/gpio/gpio-chip-info.c

Source group: `group-004617-5803f7c41d8a`
Grouped report: `Docs/researches/groups/group-004617-5803f7c41d8a_research.md`

## `sources/bpf-next/tools/testing/selftests/gpio/gpio-chip-info.c`
- Purpose: tiny CLI to fetch `gpiochip_info` via `GPIO_GET_CHIPINFO_IOCTL` and print `name`, `label`, or `num-lines`.
- Important symbols/config: `struct gpiochip_info`, argument contract `gpio-chip-info <chip path> [name|label|num-lines]`, and direct `open()` + `ioctl()` flow.
- Integration/risk/study: used by shell tests as a stable bridge from configfs-created devices to kernel cdev state. Error handling is simple; unknown subcommands and ioctl/open failures terminate immediately.
