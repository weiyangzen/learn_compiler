# Research: sources/bpf-next/sound/usb/caiaq/input.c

Source group: `group-004403-c68c11c4f780`
Grouped report: `Docs/researches/groups/group-004403-c68c11c4f780_research.md`

## `sources/bpf-next/sound/usb/caiaq/input.c`
- Purpose: optional Linux input-device layer for caiaq controllers, translating device IO/ERP/analog reports into key and absolute events.
- Important symbols: large product-specific keycode tables; `decode_erp()` converts dual-phase endless rotary readings into 0..999 positions; `snd_caiaq_input_read_*()` parse EP1 or EP4 payloads; `snd_usb_caiaq_ep4_reply_dispatch()` handles bulk endpoint 4 for newer controllers; `snd_usb_caiaq_input_init()` configures capabilities per product and may allocate `ep4_in_urb`.
- Dependencies/config: compiled only with `CONFIG_SND_USB_CAIAQ_INPUT`; depends on Linux input subsystem, product IDs, EP1 auto-message settings, and optional EP4 bulk traffic.
- Integration role: extra HID-like surface layered on top of the same audio device for controller products.
- Risks: product-specific parsing is dense and brittle; some `absbit` manipulation for MASCHINE pads uses direct bit arithmetic that merits scrutiny; dispatch paths assume minimum message sizes and otherwise silently requeue.
- Study notes: older devices receive input via EP1 auto-messages, while X1/S4/Maschine use EP4 bulk input for richer state.
