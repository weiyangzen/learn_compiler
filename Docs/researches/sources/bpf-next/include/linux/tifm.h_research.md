# Research: sources/bpf-next/include/linux/tifm.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/tifm.h`
- Purpose: TI FlashMedia host/socket/driver interface with register definitions.
- Important symbols: host/socket register offsets, bit masks (`TIFM_CTRL_*`, `TIFM_FIFO_*`, `TIFM_DMA_*`), card types, structs `tifm_dev`, `tifm_driver`, `tifm_adapter`, and allocation/registration/DMA mapping helpers.
- Dependencies: PCI, workqueues, spinlocks, scatterlists, device model.
- Integration role: host controller drivers allocate `tifm_adapter`/`tifm_dev` objects and media drivers bind via `tifm_driver` to sockets representing specific card types.
- Risks/study notes: MMIO register constants are the hardware contract; adapter/socket structs expose callbacks for card/data events and media switching, so concurrency around interrupt/work paths is important.
