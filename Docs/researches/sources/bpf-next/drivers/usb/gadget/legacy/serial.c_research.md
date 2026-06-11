# Research: sources/bpf-next/drivers/usb/gadget/legacy/serial.c

Source group: `group-003421-772ad4e913cd`
Grouped report: `Docs/researches/groups/group-003421-772ad4e913cd_research.md`

## `sources/bpf-next/drivers/usb/gadget/legacy/serial.c`
- Purpose: legacy serial gadget driver that can expose one or more ports as CDC ACM, CDC OBEX, or vendor-specific `gser`.
- Important symbols/config: module params `use_acm`, `use_obex`, `n_ports`, and runtime-toggle `enable`; `device_desc` and `serial_config_driver` are finalized in `gserial_init()` based on mode; `enable_set()` allows probing/unregistering the composite driver at runtime.
- Dependencies/integration: depends on `u_serial`; `serial_register_ports()` repeatedly gets function instances (`"acm"`, `"obex"`, or `"gser"`) and adds them to one configuration; composite registration is done manually with `usb_composite_probe()` rather than `module_usb_composite_driver()`.
- Risks: arrays `fi_serial[]`/`f_serial[]` are bounded by `MAX_U_SERIAL_PORTS` but `n_ports` is a module parameter and validation is not shown here; runtime enable/disable path changes module lifecycle semantics and could interact with open TTY users unexpectedly.
- Study notes: read `gserial_init()` for descriptor/config selection and `serial_register_ports()` for multi-port composition and rollback.
