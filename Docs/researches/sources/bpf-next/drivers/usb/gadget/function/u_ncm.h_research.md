# Research: sources/bpf-next/drivers/usb/gadget/function/u_ncm.h

Source group: `group-003419-01d006609f43`
Grouped report: `Docs/researches/groups/group-003419-01d006609f43_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/u_ncm.h`
- Purpose: option container for the NCM USB Ethernet function.
- Key symbols: `struct f_ncm_opts` adds NCM-specific state on top of shared netdev/bind bookkeeping: OS descriptor group, extended compatibility ID, and `max_segment_size`.
- Dependencies: USB composite, configfs group handling, OS descriptors, networking types.
- Integration role: function code can expose both network configuration and Microsoft OS descriptor metadata for NCM.
- Risks: no `bound` flag here, unlike ECM/EEM; users rely on `bind_count` only. OS descriptor buffers must match userspace expectations elsewhere.
- Study notes: `max_segment_size` is the only transport-tuning field visible here.
