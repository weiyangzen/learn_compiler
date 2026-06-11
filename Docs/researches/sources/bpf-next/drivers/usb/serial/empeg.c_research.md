# Research: sources/bpf-next/drivers/usb/serial/empeg.c

Source group: `group-003451-ae1dc89e3aeb`
Grouped report: `Docs/researches/groups/group-003451-ae1dc89e3aeb_research.md`

## `sources/bpf-next/drivers/usb/serial/empeg.c`
- Purpose: Minimal usb-serial binding for the Empeg Mark I/II player.
- Important symbols/configuration: Single VID/PID match in `id_table`, one-port `usb_serial_driver`, `bulk_out_size = 256`, `empeg_startup()` sanity-checking configuration `1`, and `empeg_init_termios()` forcing a fixed raw-ish 115200 8N1 profile.
- Dependencies: Mostly generic usb-serial behavior. It uses only attach-time reset (`usb_reset_configuration`) and tty termios helpers.
- Integration role: This is a thin adapter over the generic usb-serial core. The only device-specific behavior is resetting the active configuration and constraining initial termios.
- Risks: Hardcoded assumptions are explicit: configuration value must be `1`, and the device is treated as effectively fixed-speed. There is no visible custom read/write/error handling here, so any protocol nuance must live entirely behind generic bulk transport.
- Study notes: Useful as a contrast file: it shows the minimum surface area needed for a usb-serial driver when the device behaves like a straightforward byte stream.
