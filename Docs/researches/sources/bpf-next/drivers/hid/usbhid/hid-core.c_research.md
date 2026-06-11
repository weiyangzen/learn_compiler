# Research: sources/bpf-next/drivers/hid/usbhid/hid-core.c

Source group: `group-001871-3afe39770e8a`
Grouped report: `Docs/researches/groups/group-001871-3afe39770e8a_research.md`

## `sources/bpf-next/drivers/hid/usbhid/hid-core.c`
Purpose: full USB HID transport implementation. It parses HID descriptors, allocates URBs/buffers, manages interrupt/control/output queues, handles suspend/resume/reset, exposes HID low-level ops, and registers the USB driver.

Important symbols/configuration: module params (`mousepoll`, `jspoll`, `kbpoll`, `ignoreled`, `quirks`), URB lifecycle helpers (`hid_start_in()`, `hid_submit_out()`, `hid_submit_ctrl()`), completion/error paths (`hid_irq_in()`, `hid_irq_out()`, `hid_ctrl()`, `hid_io_error()`), queue restart logic, descriptor parsing `usbhid_parse()`, device lifecycle (`usbhid_probe()`, `usbhid_disconnect()`), power management, and exported `hid_is_usb()`.

Dependencies: USB core, HID core, hiddev/hidraw hooks, PID FF init, autosuspend APIs, timers/workqueues, and `usbhid.h` private structures not shown here.

Integration role: canonical HID transport for USB interfaces with HID class descriptors. It bridges USB interrupt/control transfers to the generic HID parser and report model.

Risks: queueing and autosuspend interactions are intricate; both output and control paths unlink timed-out URBs under lock-dropping sections to avoid deadlocks. `usbhid_parse()` tolerates malformed HID descriptor counts by rewriting `bNumDescriptors` based on length, which is pragmatic but hides some firmware bugs. Resume path ignores the return value from `hid_resume_common()` and always returns `0`, so failures are logged/debugged rather than propagated.

Study notes: the file is organized around transport state machines, not just probe/remove. For reading flow, start with `usb_hid_driver`, then `usbhid_probe()`, `usbhid_parse()`, `usbhid_start()`, input/output URB handlers, and finally suspend/reset logic. The module parameters materially alter runtime behavior, especially polling interval overrides and LED-based autosuspend behavior.
