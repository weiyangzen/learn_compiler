# Research: sources/bpf-next/drivers/usb/host/fhci-mem.c

Source group: `group-003433-5105d09b5672`
Grouped report: `Docs/researches/groups/group-003433-5105d09b5672_research.md`

## `sources/bpf-next/drivers/usb/host/fhci-mem.c`
- Purpose: small object lifecycle for FHCI endpoint descriptors (`ed`) and transfer descriptors (`td`).
- Important symbols/config: `init_td()`, `init_ed()`, `get_empty_td()`, `fhci_recycle_empty_td()`, `fhci_get_empty_ed()`, `fhci_recycle_empty_ed()`, `fhci_td_fill()`. These functions initialize list heads and attach TD metadata back to `urb_priv`.
- Dependencies: FHCI freelists `empty_tds`/`empty_eds`, slab allocators, Linux list API, and FHCI structures from `fhci.h`.
- Integration role: provides the lightweight descriptor pool used by URB queueing and completion code. `fhci_td_fill()` is the common constructor for transfer units across control/bulk/intr/iso paths.
- Risks/study notes: allocation fallback uses `GFP_ATOMIC`, implying these can execute in locked/IRQ-sensitive paths; `fhci_td_fill()` assumes `urb_priv->tds[index]` exists and was sized correctly by enqueue logic; descriptor reset is aggressive (`memset`) so any future added fields must tolerate full zeroing.
