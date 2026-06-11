# Research: sources/bpf-next/drivers/usb/gadget/udc/bdc/bdc_ep.h

Source group: `group-003423-c0a6aeb18bf6`
Grouped report: `Docs/researches/groups/group-003423-c0a6aeb18bf6_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/bdc/bdc_ep.h`
- Purpose: endpoint-layer public API for BDC internals.
- Important symbols: `bdc_init_ep`, `bdc_ep_disable`, `bdc_ep_enable`, `bdc_free_ep`.
- Integration role: consumed mainly by `bdc_udc.c` and core lifetime code.
- Study notes: very small header; the actual behavior is all in `bdc_ep.c`.
