# Research: sources/bpf-next/drivers/input/mouse/gpio_mouse.c

Source group: `group-002027-2b4e6041a859`
Grouped report: `Docs/researches/groups/group-002027-2b4e6041a859_research.md`

## `sources/bpf-next/drivers/input/mouse/gpio_mouse.c`
Purpose: platform driver that synthesizes a relative mouse from GPIO direction/button lines using input polling. Important symbols are `struct gpio_mouse`, `gpio_mouse_scan()`, and `gpio_mouse_probe()` which reads device properties (`scan-interval-ms`) and GPIO descriptors (`up`, `down`, `left`, `right`, optional button lines). Dependencies are platform device/property APIs, GPIO consumer API, OF matching, and the input polling helper (`input_setup_polling`). Integration role: unlike PS/2/serio drivers, this is a standalone platform input device for board-described hardware. Risks/study notes: motion is a simple `right-left` / `down-up` delta per poll, so speed/acceleration are entirely determined by poll interval and electrical state; the debug message prints missing buttons rather than present ones, which is easy to misread.
