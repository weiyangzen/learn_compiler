# Research: sources/bpf-next/drivers/usb/gadget/legacy/printer.c

Source group: `group-003421-772ad4e913cd`
Grouped report: `Docs/researches/groups/group-003421-772ad4e913cd_research.md`

## `sources/bpf-next/drivers/usb/gadget/legacy/printer.c`
- Purpose: standalone printer gadget wrapper around the `printer` USB function.
- Important symbols/config: module params `iSerialNum`, `iPNPstring`, and `qlen`; descriptor defaults use NetChip VID/PID; `printer_cfg_driver` is one self-powered configuration.
- Dependencies/integration: uses `u_printer.h`; `printer_bind()` obtains `"printer"` function instance, fills `f_printer_opts` (`minor`, queue length, PnP string), assigns dynamic strings/OTG descriptors, and adds the function to the configuration.
- Risks: PnP string ownership is partly delegated to printer cleanup when dynamically duplicated; global `fi_printer`/`f_printer` again imply module-global singleton assumptions.
- Study notes: useful example of function-option setup before `usb_get_function()` and of passing module parameters into a function instance.
