# Research: sources/bpf-next/drivers/usb/gadget/udc/bdc/Makefile

Source group: `group-003423-c0a6aeb18bf6`
Grouped report: `Docs/researches/groups/group-003423-c0a6aeb18bf6_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/bdc/Makefile`
- Purpose: object composition for the BDC driver.
- Important configuration: `bdc.o` is built from `bdc_core.o bdc_cmd.o bdc_ep.o bdc_udc.o`, with `bdc_dbg.o` added only under `CONFIG_USB_GADGET_VERBOSE`.
- Integration role: shows the module is split into core/hardware control, command submission, endpoint logic, UDC glue, and optional verbose debug support.
- Study notes: debug code is compile-time optional, not just runtime gated.
