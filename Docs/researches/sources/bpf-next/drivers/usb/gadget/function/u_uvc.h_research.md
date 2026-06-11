# Research: sources/bpf-next/drivers/usb/gadget/function/u_uvc.h

Source group: `group-003419-01d006609f43`
Grouped report: `Docs/researches/groups/group-003419-01d006609f43_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/u_uvc.h`
- Purpose: configfs/legacy option structure for USB Video Class gadget functions.
- Key symbols: `struct f_uvc_opts` stores streaming interval/maxpacket/maxburst, interface numbers, function name, last unit ID, interrupt-endpoint enable, control/streaming descriptor pointer sets for FS/HS/SS, default configfs-owned control descriptors, extension-unit list, dynamically allocated streaming descriptor arrays, custom string indices, lock/refcount, and legacy-only `header`.
- Dependencies: USB composite, USB video descriptors, mutexes, lists, and `uvcg_streaming_header` from surrounding UVC code.
- Integration role: unifies configfs-managed descriptor composition and legacy gadget overrides in a single option object.
- Risks: many descriptor pointer arrays have dual ownership rules called out in comments; mixing configfs and legacy expectations would be dangerous. Runtime allocation is needed because streaming descriptor count is not known ahead of time.
- Study notes: comments sharply distinguish which fields configfs may mutate and which legacy gadgets must override, making this header mostly a descriptor-ownership contract.
