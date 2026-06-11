# Research: sources/bpf-next/drivers/usb/gadget/function/u_eem.h

Source group: `group-003419-01d006609f43`
Grouped report: `Docs/researches/groups/group-003419-01d006609f43_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/u_eem.h`
- Purpose: option container for the EEM USB Ethernet function instance.
- Key symbols: `struct f_eem_opts` mirrors ECM state: `func_inst`, `net`, `bound`, `bind_count`, `lock`, `refcnt`.
- Dependencies: USB composite framework and Linux `net_device`.
- Integration role: supports configfs/legacy lifetime management for EEM functions using the common Ethernet utility layer.
- Risks: same as `u_ecm.h`; this is metadata only, so correctness depends on users honoring `bound`/`bind_count`.
- Study notes: ECM/EEM option headers are structurally parallel, implying shared configfs patterns elsewhere.
