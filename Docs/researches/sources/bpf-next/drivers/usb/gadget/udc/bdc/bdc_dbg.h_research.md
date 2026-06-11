# Research: sources/bpf-next/drivers/usb/gadget/udc/bdc/bdc_dbg.h

Source group: `group-003423-c0a6aeb18bf6`
Grouped report: `Docs/researches/groups/group-003423-c0a6aeb18bf6_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/bdc/bdc_dbg.h`
- Purpose: conditional debug API wrapper.
- Important configuration: real declarations are exposed only with `CONFIG_USB_GADGET_VERBOSE`; otherwise inline no-op stubs compile callers away.
- Integration role: keeps debug instrumentation lightweight in normal builds.
- Study notes: this pattern explains why core/endpoint files can call debug helpers unconditionally.
