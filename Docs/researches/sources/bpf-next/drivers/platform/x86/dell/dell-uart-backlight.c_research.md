# Research: sources/bpf-next/drivers/platform/x86/dell/dell-uart-backlight.c

Source group: `group-003083-45c2ee515341`
Grouped report: `Docs/researches/groups/group-003083-45c2ee515341_research.md`

## `sources/bpf-next/drivers/platform/x86/dell/dell-uart-backlight.c`
Purpose: Dell AIO backlight driver that talks to a UART-attached controller through `serdev`, then exposes a standard Linux `backlight_device`. Important symbols are the frame/command constants (`DELL_SOF`, `CMD_*`), `struct dell_uart_backlight`, the synchronous request path `dell_uart_bl_command()`, and the receive-state machine `dell_uart_bl_receive()`. Dependencies are ACPI backlight policy (`acpi_video_get_backlight_type()`), `serdev`, `backlight`, and a helper from `../serdev_helpers.h` to locate the controller. Integration is two-stage: a platform driver decides whether Dell UART backlight is the active ACPI backlight type, then manually allocates/binds a serdev child because normal OF/ACPI serdev matching is unavailable. Risks/study notes: response assembly is stateful and single-command-at-a-time under a mutex; late/out-of-band bytes are dropped; power state is write-only and mirrored in RAM because firmware has no readback command; probe ordering matters because the serdev driver is dynamically registered and attached.
