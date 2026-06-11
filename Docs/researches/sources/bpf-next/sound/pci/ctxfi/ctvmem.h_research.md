# Research: sources/bpf-next/sound/pci/ctxfi/ctvmem.h

Source group: `group-004243-c7f14ae2ca92`
Grouped report: `Docs/researches/groups/group-004243-c7f14ae2ca92_research.md`

## `sources/bpf-next/sound/pci/ctxfi/ctvmem.h`
- Purpose: declarations for card virtual-memory/page-table management.
- Important symbols: `CT_PTP_NUM`, `CT_PAGE_SIZE/SHIFT/ALIGN`, `struct ct_vm_block`, `struct ct_vm` with `map`, `unmap`, `get_ptp_phys`.
- Integration/study notes: page size is fixed to 4 KiB to match chip handling used here; `get_ptp_phys()` is part of the transport setup contract.
