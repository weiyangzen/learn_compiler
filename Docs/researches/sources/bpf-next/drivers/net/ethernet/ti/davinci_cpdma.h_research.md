# Research: sources/bpf-next/drivers/net/ethernet/ti/davinci_cpdma.h

Source group: `group-002667-a5862975ae1d`
Grouped report: `Docs/researches/groups/group-002667-a5862975ae1d_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/davinci_cpdma.h`
- Purpose: CPDMA public API, controller parameters, stats, and control enum.
- Important symbols: `struct cpdma_params` describes register windows, descriptor memory, channel count, and extended-register support; `struct cpdma_chan_stats` exposes queue/teardown counters; `enum cpdma_control` names extended control/status fields.
- Configuration: `CPDMA_MAX_CHANNELS` is `BITS_PER_LONG`; RX status helpers include `CPDMA_RX_SOURCE_PORT()` and `CPDMA_RX_VLAN_ENCAP`.
- Dependencies: Linux `device`, DMA types, and callers that provide MMIO bases and callbacks.
- Integration role: consumed by `davinci_emac.c` and other TI MAC drivers to create controllers/channels and control rates, weights, IRQs, and descriptor counts.
- Risks: public API exposes low-level control sequencing requirements not encoded in types, especially around active/idle states and TX-only rate shaping.
- Study notes: this header is enough to identify what the MAC driver is expected to supply versus what CPDMA owns internally.
