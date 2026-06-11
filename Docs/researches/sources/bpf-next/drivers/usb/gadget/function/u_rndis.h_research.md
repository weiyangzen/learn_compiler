# Research: sources/bpf-next/drivers/usb/gadget/function/u_rndis.h

Source group: `group-003419-01d006609f43`
Grouped report: `Docs/researches/groups/group-003419-01d006609f43_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/u_rndis.h`
- Purpose: option container for the RNDIS gadget function.
- Key symbols: `struct f_rndis_opts` includes vendor/manufacturer identity, shared `net_device`, bind bookkeeping, Microsoft OS descriptor metadata, USB class/subclass/protocol bytes, mutex, and refcount. `rndis_borrow_net()` lets legacy code inject an existing netdev.
- Dependencies: USB composite, configfs group handling, OS descriptors, networking types.
- Integration role: wraps both USB descriptor identity and network-device lifetime for RNDIS functions, which often need Windows-oriented compatibility descriptors.
- Risks: `manufacturer` is a raw pointer with no ownership info here. `borrowed_net` changes who registers/frees the netdev, so callers must honor that split.
- Study notes: this struct is richer than ECM/EEM because RNDIS needs both protocol identity fields and OS-descriptor hooks.
