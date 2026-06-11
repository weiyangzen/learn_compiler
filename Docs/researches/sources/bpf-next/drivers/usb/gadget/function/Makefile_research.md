# Research: sources/bpf-next/drivers/usb/gadget/function/Makefile

Source group: `group-003414-944ec911fc6f`
Grouped report: `Docs/researches/groups/group-003414-944ec911fc6f_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/Makefile`
- Purpose: Kbuild manifest for gadget function drivers and shared helper objects in `drivers/usb/gadget/function`.
- Important symbols/configuration: per-function object aggregates such as `usb_f_acm-y := f_acm.o`, `usb_f_ecm-y := f_ecm.o`, `usb_f_rndis-y := f_rndis.o rndis.o`, `usb_f_uvc-y := ...`. Build inclusion is controlled by `CONFIG_USB_F_*` and shared helper configs like `CONFIG_USB_U_SERIAL`, `CONFIG_USB_U_ETHER`, `CONFIG_USB_U_AUDIO`. `ccflags-y` exposes parent gadget and UDC headers.
- Dependencies: several function objects depend on shared helpers (`u_serial.o`, `u_ether.o`, `u_audio.o`). UVC conditionally adds `uvc_trace.o` only when `CONFIG_TRACING` is enabled.
- Integration role: this is the binary-tooling map from Kconfig symbols to concrete module/object composition for function drivers consumed by composite/configfs gadgets.
- Risks: object grouping matters for symbol resolution and module boundaries; changing a helper from shared object to per-function object changes linkage and reuse semantics.
- Study notes: for this subset, ACM/ECM/EEM all sit under the same build system but differ in shared helper dependency: ACM uses `u_serial`, ECM/EEM use `u_ether`.
