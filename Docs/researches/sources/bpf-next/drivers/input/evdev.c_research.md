# Research: sources/bpf-next/drivers/input/evdev.c

Source group: `group-002015-be22be66f9c3`
Grouped report: `Docs/researches/groups/group-002015-be22be66f9c3_research.md`

## `sources/bpf-next/drivers/input/evdev.c`
- Purpose: implements `/dev/input/event*` character devices that expose raw input events, writes/injection, polling, async notification, and the large evdev ioctl surface.
- Important symbols: `struct evdev`, `struct evdev_client`, per-client ring buffer with `head/tail/packet_head`, filtering via `evmasks`, exclusive access via `evdev_grab()`, timestamp clock selection via `evdev_set_clk_type()`, and main ioctl dispatcher `evdev_do_ioctl()`.
- Dependencies: input core (`input_open_device`, `input_inject_event`, `input_get_timestamp`, keycode/FF helpers), MT helpers, `input-compat.h` for 32-bit user ABI translation, RCU/list locking, `cdev`/`device` infrastructure.
- Integration role: registered as an `input_handler`; `evdev_connect()` allocates a minor and char device, `evdev_events()` fans device events into client queues, and file ops map userspace reads/writes/ioctls onto input core operations.
- Risks/study notes: correctness depends on mixed mutex/spinlock/RCU ordering; overflow intentionally rewrites queue state to inject `SYN_DROPPED`; `EVIOCG*` state reads flush queued events of same type to avoid duplicate state; compat/endian bit packing in `bits_to_user()/bits_from_user()` is ABI-sensitive.
