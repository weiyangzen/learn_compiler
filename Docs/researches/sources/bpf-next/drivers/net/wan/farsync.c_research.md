# Research: sources/bpf-next/drivers/net/wan/farsync.c

Source group: `group-002717-e87ea6daf982`
Grouped report: `Docs/researches/groups/group-002717-e87ea6daf982_research.md`

## `sources/bpf-next/drivers/net/wan/farsync.c`
- Purpose: PCI WAN/HDLC driver for FarSync T-series cards. It manages card reset/download/startup, shared-memory descriptor rings, interrupt handling, optional PLX9054 DMA, generic HDLC integration, and private ioctls for firmware/configuration.
- Important symbols/config: `FST_MAX_PORTS`, `FST_MAX_CARDS`, `SMC_VERSION`, `FST_MEMSIZE`, shared-memory structs (`txdesc`, `rxdesc`, `fst_shared`), mailbox commands (`STARTPORT`, `STOPPORT`, `ABORTTX`), module params (`fst_txq_low/high`, `fst_max_reads`, exclusion list), and card/port state structs (`fst_card_info`, `fst_port_info`).
- Dependencies: PCI core, generic HDLC (`alloc_hdlcdev`, `register_hdlc_device`, `hdlc_ioctl`, `hdlc_type_trans`), netdevice APIs, coherent DMA, tasklets, low-level I/O (`readb/writeb`, `outl/outw`), and the user/kernel ABI in `farsync.h`.
- Integration role: bridges firmware-owned shared memory and Linux networking. Open/close maps to mailbox start/stop, RX/TX rings feed skb traffic, custom ioctls expose firmware download/reset/configuration, and TE1 alarm/V.24 signal changes drive carrier state.
- Risks: global tasklets and global work bitmaps are shared across all cards, but `fst_remove_one()` kills those global tasklets during removal of a single card, which can disrupt remaining cards. `no_of_cards_added` only increments, so repeated hotplug/removal can eventually exhaust the lifetime card index space even if few cards remain. DMA channels are card-global, so one RX and one TX DMA transfer serialize all ports on a card. Error handling/state transitions are firmware-coupled and largely trust the shared-memory contract.
- Study notes: the core execution path is `fst_intr()` -> queued bottom halves -> `fst_intr_rx()` / `do_bottom_half_tx()`. TX uses a software queue per port plus a 2-entry firmware ring. RX assumes one full frame per hardware buffer and treats multi-buffer frames as errors. The private ioctl path also doubles as firmware loader/control surface.
