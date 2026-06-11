# Research: sources/bpf-next/drivers/usb/gadget/function/u_ether_configfs.h

Source group: `group-003419-01d006609f43`
Grouped report: `Docs/researches/groups/group-003419-01d006609f43_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/u_ether_configfs.h`
- Purpose: macro library that generates repetitive configfs attribute handlers for USB Ethernet function option objects.
- Key symbols: macros create `configfs_item_operations` release handlers and read/write attrs for `dev_addr`, `host_addr`, `qmult`, `ifname`, and generic `u8` fields.
- Dependencies: configfs conventions, per-function `to_f_<name>_opts()` helpers, and the public `gether_*` API.
- Integration role: ECM/EEM/NCM/RNDIS/subset function implementations can include this header to synthesize consistent configfs files without duplicating boilerplate.
- Risks: lock/refcount policy is baked into the macros; all stores reject mutation when `opts->refcnt` is nonzero. The generated code assumes each option struct exposes matching `lock`, `refcnt`, and `net` members.
- Study notes: store handlers follow the common kernel pattern of returning `len` on success. `USB_ETHER_CONFIGFS_ITEM_ATTR_U8_RW` is broader than networking and writes directly to an option field via `sscanf`.
