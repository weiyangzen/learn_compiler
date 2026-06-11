# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/dma.h

Source group: `group-002772-170b190d76ca`
Grouped report: `Docs/researches/groups/group-002772-170b190d76ca_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/dma.h`
- **Purpose:** DMA register/descriptor definitions and public interfaces for `dma.c`.
- **Important symbols/config:** Full 32-bit and 64-bit DMA register layouts, descriptor bitfields, ring sizing constants, RX frame offsets/buffer sizes, pointer poison helpers, `enum b43_dmatype`, `enum b43_addrtype`, `struct b43_dmadesc_meta`, `struct b43_dma_ops`, and `struct b43_dmaring`.
- **Integration role:** Encodes the hardware-facing descriptor ABI and the software ring bookkeeping layout used throughout DMA transport.
- **Dependencies:** Uses `IEEE80211_MAX_FRAME_LEN`, `ERR_PTR`, and core `b43` types.
- **Risks:** Register and descriptor bit definitions are hardware contracts; wrong values would silently corrupt TX/RX. The flexible-array `meta[]` and cached `txhdr_cache` make sizing logic important.
- **Study notes:** Read together with `dma.c`; this header tells you what each ring object must track and what controller state is touched.
