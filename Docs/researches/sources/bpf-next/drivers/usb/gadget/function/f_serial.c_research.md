# Research: sources/bpf-next/drivers/usb/gadget/function/f_serial.c

Source group: `group-003417-e2c63fcad193`
Grouped report: `Docs/researches/groups/group-003417-e2c63fcad193_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/f_serial.c`
- Purpose: implements a minimal vendor-specific USB serial function using `gserial`, with no control protocol beyond raw bulk IN/OUT traffic.
- `struct f_gser` is small: embedded `gserial`, assigned interface ID, and allocated serial line number.
- Descriptors are a single vendor-class interface with two bulk endpoints across FS/HS/SS. A single string table exposes “Generic Serial”.
- Runtime behavior is centered in `gser_set_alt()`: on activation/reset it disconnects any existing session, configures endpoints by speed, then calls `gserial_connect()`. `gser_disable()` disconnects; `gser_resume()` / `gser_suspend()` forward power-management events into `gserial`.
- `gser_bind()` lazily allocates a global string ID, allocates one interface ID and endpoint pair, mirrors endpoint addresses into HS/SS descriptors, and assigns descriptor tables.
- Configfs integration uses `struct f_serial_opts`; attributes expose `port_num` and, when `CONFIG_U_SERIAL_CONSOLE` is enabled, a `console` toggle wired to `gserial_set_console()` / `gserial_get_console()`.
- Instance lifecycle is straightforward: `gser_alloc_inst()` reserves a serial line with `gserial_alloc_line()`, `gser_unbind()` disconnects before freeing descriptors, and `DECLARE_USB_FUNCTION_INIT(gser, ...)` registers the function.
- Risks/study notes: mutable global descriptors/string IDs mean multi-instance behavior relies on serialized bind paths; there is no class-standard host interoperability story, so host driver support is external; unlike OBEX, this function does include SuperSpeed descriptors.
