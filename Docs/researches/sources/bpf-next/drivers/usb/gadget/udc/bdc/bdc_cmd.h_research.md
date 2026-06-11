# Research: sources/bpf-next/drivers/usb/gadget/udc/bdc/bdc_cmd.h

Source group: `group-003423-c0a6aeb18bf6`
Grouped report: `Docs/researches/groups/group-003423-c0a6aeb18bf6_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/bdc/bdc_cmd.h`
- Purpose: public prototypes for command helpers implemented in `bdc_cmd.c`.
- Important symbols: declarations for addressing, endpoint configure/deconfigure/stop/stall, dequeue-pointer update, and remote wake commands.
- Integration role: consumed by endpoint and UDC layers.
- Study notes: small header, but it defines the command API surface between policy code and hardware-command code.
