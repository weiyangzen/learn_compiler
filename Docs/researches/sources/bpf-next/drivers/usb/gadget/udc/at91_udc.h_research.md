# Research: sources/bpf-next/drivers/usb/gadget/udc/at91_udc.h

Source group: `group-003422-4f506cbf6f7c`
Grouped report: `Docs/researches/groups/group-003422-4f506cbf6f7c_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/at91_udc.h`
- Purpose: register map and shared data definitions for the AT91 UDP gadget driver.
- Important symbols: UDP register offsets/bitfields (`AT91_UDP_*`), endpoint state structs `struct at91_ep`, controller struct `struct at91_udc`, SoC capability hooks `struct at91_udc_caps`, and queue object `struct at91_request`.
- ABI/tooling relevance: this header captures the binary register contract for frame/status/CSR/FIFO handling, including endpoint type encoding and interrupt masks used throughout `at91_udc.c`.
- Dependencies: Linux gadget core types, GPIO descriptors, clocks, timers/workqueues, regmap, and platform glue.
- Integration role: `at91_udc.c` depends on the exact layout of these structs for endpoint arrays, lock ownership, VBUS handling, suspend state, and address/config ACK deferral.
- Risks/study notes: `MINIMUS_INTERRUPTUS` encodes the minimal IRQ set expected after reset; debug macros (`DBG`, `VDBG`, `PACKET`) are compile-time filtered; CSR bits have overloaded meanings for non-iso vs iso endpoints, so changes must track endpoint type carefully.
