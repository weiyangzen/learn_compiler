# Research: sources/bpf-next/drivers/usb/gadget/function/f_acm.c

Source group: `group-003414-944ec911fc6f`
Grouped report: `Docs/researches/groups/group-003414-944ec911fc6f_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/f_acm.c`
- Purpose: CDC ACM serial function driver layered on generic `gserial`. It adds CDC control/notification semantics around a serial data path.
- Important symbols: `struct f_acm` stores `gserial`, interface IDs, notify endpoint/request, line coding, handshake bits, and serial-state flags. Descriptor tables cover FS/HS/SS, including IAD, control/data interfaces, CDC functional descriptors, bulk endpoints, and interrupt notify endpoint. `acm_setup()` handles `SET_LINE_CODING`, `GET_LINE_CODING`, `SET_CONTROL_LINE_STATE`, and `SEND_BREAK`. `acm_set_alt()` enables notify or data endpoints by interface ID. `acm_cdc_notify()` and `acm_notify_serial_state()` send CDC serial-state notifications.
- Dependencies/configuration: depends on `u_serial.h`/`gserial_*` helpers, composite helpers (`usb_interface_id`, `usb_assign_descriptors`, `config_ep_by_speed`), and optional `CONFIG_U_SERIAL_CONSOLE` configfs attribute exposure. `f_serial_opts` provides `port_num` and `protocol`.
- Integration role: allocates two interfaces and three endpoints during bind, copies descriptors per instance, and then lets the composite framework dispatch class requests and altsetting changes into it. Configfs/userspace can instantiate it via the declared USB function init hook.
- Risks: descriptor arrays reuse static globals that are patched during bind; concurrent multi-instance binding depends on copied descriptor installation happening after global templates are patched. `acm_ss_function` ordering is subtle and includes repeated use of `acm_ss_bulk_comp_desc`; descriptor consumers must tolerate that exact layout. EP0 request completion temporarily swaps `ep0->driver_data`/`req->complete`.
- Study notes: the driver intentionally does minimal semantic enforcement of modem control; many host requests are only stored, not acted on. Follow `acm_bind()` to see the standard kernel gadget-function pattern: strings -> interface IDs -> endpoints -> request allocation -> per-speed descriptor assignment.
