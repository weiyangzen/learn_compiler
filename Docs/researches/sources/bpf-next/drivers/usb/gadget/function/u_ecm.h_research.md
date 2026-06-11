# Research: sources/bpf-next/drivers/usb/gadget/function/u_ecm.h

Source group: `group-003419-01d006609f43`
Grouped report: `Docs/researches/groups/group-003419-01d006609f43_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/u_ecm.h`
- Purpose: option container for the ECM USB Ethernet function instance.
- Key symbols: `struct f_ecm_opts` stores the function instance, shared `net_device`, legacy/shared-device binding flags, a `bind_count`, mutex, and refcount.
- Dependencies: USB composite framework and Linux `net_device`.
- Integration role: configfs or legacy gadget code can keep one network device across multiple configurations while preventing double registration.
- Risks: concurrency control is entirely by convention through `lock`; there is no helper logic here.
- Study notes: the comments clarify the distinction between pre-registered shared netdevs and self-registered per-function netdevs.
