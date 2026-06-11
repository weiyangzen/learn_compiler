# Research: sources/bpf-next/drivers/comedi/drivers/ni_usb6501.c

Source group: `group-001211-7228363baf41`
Grouped report: `Docs/researches/groups/group-001211-7228363baf41_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_usb6501.c`
Purpose: USB Comedi driver for the NI USB-6501 digital I/O device plus its simple onboard counter, with the protocol reverse-engineered and documented in comments. Important symbols/config: fixed request/response packet templates, `ni6501_port_command`, `ni6501_counter_command`, endpoint discovery/buffer allocation, DIO/counter insn handlers, and `ni6501_auto_attach`; dependencies are `comedi_usb`, bulk USB transport, endpoint descriptors, and a mutex-serialized request path.

Integration role: exposes one DIO subdevice (24 channels) and one counter subdevice (single 32-bit counter) by encoding high-level Comedi operations into vendor USB bulk packets. Risks/study notes: response validation is strict `memcmp` against templates, so protocol quirks would fail hard; packet fields are manually patched by offsets, big-endian counter payloads are handled by casting into buffers, and there is no streaming/interrupt path beyond synchronous bulk exchanges.
