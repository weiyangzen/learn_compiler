# Research: sources/bpf-next/drivers/usb/gadget/function/u_gether.h

Source group: `group-003419-01d006609f43`
Grouped report: `Docs/researches/groups/group-003419-01d006609f43_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/u_gether.h`
- Purpose: option container for the “subset” Ethernet gadget function.
- Key symbols: `struct f_gether_opts` carries `func_inst`, `net`, `bound`, `bind_count`, `lock`, `refcnt`.
- Dependencies: USB composite framework and Linux networking types.
- Integration role: same shared-netdev binding pattern as ECM/EEM, but for the subset function variant.
- Risks: no helper logic or validation in this header.
- Study notes: structurally aligned with other Ethernet option headers, which keeps configfs plumbing uniform.
