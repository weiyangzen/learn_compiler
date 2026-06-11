# Research: sources/bpf-next/drivers/input/misc/yealink.c

Source group: `group-002024-e0afc5f2fded`
Grouped report: `Docs/researches/groups/group-002024-e0afc5f2fded_research.md`

## `sources/bpf-next/drivers/input/misc/yealink.c`
USB/input/sysfs driver for the Yealink USB-P1K phone, handling keypad events, LCD segments/icons, LED, dial tone, and ringtone programming over a custom control protocol. Important pieces are `struct yealink_dev`, async URB ping-pong (`urb_ctl_callback()` / `urb_irq_callback()`), state mirrors `master` vs `copy`, LCD helpers `setChar()` / `store_line*()`, and sysfs controls for display/icons/ringtone. Dependencies are USB input APIs, coherent buffers, 7-segment mapping, custom protocol definitions from `yealink.h`, and attribute groups. Integration role spans input plus user-visible device control; risk areas include the old protocol engine, shared state between sysfs and async USB traffic, and extensive manual packet construction/checksum handling.
