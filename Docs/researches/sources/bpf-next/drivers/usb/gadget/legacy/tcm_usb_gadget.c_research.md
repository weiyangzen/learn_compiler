# Research: sources/bpf-next/drivers/usb/gadget/legacy/tcm_usb_gadget.c

Source group: `group-003421-772ad4e913cd`
Grouped report: `Docs/researches/groups/group-003421-772ad4e913cd_research.md`

## `sources/bpf-next/drivers/usb/gadget/legacy/tcm_usb_gadget.c`
- Purpose: ties the target-core-backed `"tcm"` USB function to a legacy composite gadget driver, enabling attach/detach when the function instance requests it.
- Important symbols/config: `usbg_device_desc`, string table, `fi_tcm`/`f_tcm`, and `usbg_driver`; `usb_target_gadget_init()` installs callbacks into `f_tcm_opts` so the function layer can trigger composite probe/unregister.
- Dependencies/integration: depends on `u_tcm.h`, target-core headers, and composite APIs; `usb_target_bind()` handles strings/config, `tcm_do_config()` adds the `tcm` function, and `usbg_attach()`/`usbg_detach()` are callback glue into the composite framework.
- Risks: unusual inversion of control, where the function instance decides when the composite driver attaches; no OTG/special descriptor handling here; global singleton `fi_tcm` means only one legacy attachment context.
- Study notes: the key design point is the callback registration on `f_tcm_opts`, not the tiny bind path itself.
