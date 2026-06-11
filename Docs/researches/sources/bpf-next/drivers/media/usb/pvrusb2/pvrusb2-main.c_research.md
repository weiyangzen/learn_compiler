# Research: sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-main.c

Source group: `group-002266-1bebcb75a311`
Grouped report: `Docs/researches/groups/group-002266-1bebcb75a311_research.md`

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-main.c`
- Purpose: module entrypoint and USB driver registration.
- Important symbols/configuration: global debug mask `pvrusb2_debug`, USB driver struct `pvr_driver`, probe/disconnect hooks, module metadata, and init/exit functions.
- Dependencies: USB core, context layer, device table from `pvrusb2-devattr.h`, V4L2/sysfs integration.
- Integration role: top-level glue that turns USB enumeration into a `pvr2_context` and then attaches V4L2/DVB/sysfs frontends.
- Risks: thin file, but probe failure handling depends entirely on `pvr2_context_create`; any resource ordering bugs live downstream.
- Study notes: this file is mostly registration glue; use it to identify the real lifecycle root (`pvr2_context_create` and `pvr_setup_attach`).
