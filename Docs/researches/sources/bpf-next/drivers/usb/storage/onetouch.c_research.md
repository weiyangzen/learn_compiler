# Research: sources/bpf-next/drivers/usb/storage/onetouch.c

Source group: `group-003459-c3cc4b82e2c0`
Grouped report: `Docs/researches/groups/group-003459-c3cc4b82e2c0_research.md`

## `sources/bpf-next/drivers/usb/storage/onetouch.c`
- Purpose: adds an input-device side channel for Maxtor OneTouch button events on top of the normal usb-storage function.
- Important symbols/config: `usb_onetouch` owns the interrupt URB, coherent DMA buffer, and `input_dev`; `usb_onetouch_irq()` reports `KEY_PROG1` when bit `0x02` is present in the 2-byte interrupt packet; `onetouch_connect_input()` assumes endpoint 2 of a 3-endpoint interface is the interrupt-in endpoint.
- Dependencies/integration: uses usb-storage probe flow unchanged for storage, but stores `usb_onetouch` in `us->extra`, installs `extra_destructor`, and under `CONFIG_PM` registers `suspend_resume_hook` to stop/restart the URB.
- Risks/study notes: endpoint layout is hard-coded and device-specific; error handling depends on input/USB core ownership rules; this file is mostly orthogonal to storage transport and is useful to study as an example of a composite “extra function” layered onto `us_data`.
