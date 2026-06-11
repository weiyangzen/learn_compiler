# Research: sources/bpf-next/include/uapi/linux/gpio.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/gpio.h`
Purpose: Main GPIO character-device UAPI, containing both modern ABI v2 and deprecated ABI v1.
Important symbols: v2 types `gpiochip_info`, `gpio_v2_line_flag`, `gpio_v2_line_attribute`, `gpio_v2_line_config`, `gpio_v2_line_request`, `gpio_v2_line_info`, `gpio_v2_line_event`, plus legacy v1 structs and ioctls (`gpiohandle_request`, `gpioevent_request`, `GPIO_GET_LINEHANDLE_IOCTL`, etc.).
Dependencies/integration: Uses `<linux/const.h>`, `<linux/ioctl.h>`, `<linux/types.h>`; consumed by libgpiod-like tooling and direct userspace ioctl callers.
Risks/study notes: The header explicitly preserves alignment with `__aligned_u64` and padding arrays, so structure layout is central. v1 is deprecated but still shipped, meaning any code interacting with mixed environments must distinguish v1/v2 ioctl families carefully.
