# Research: sources/bpf-next/drivers/dma/ppc4xx/adma.h

Source group: `group-001268-8fefb01e09ef`
Grouped report: `Docs/researches/groups/group-001268-8fefb01e09ef_research.md`

## `sources/bpf-next/drivers/dma/ppc4xx/adma.h`
- **Purpose:** Private driver header defining PPC440SP(e) ADMA device/channel/software-descriptor structures and descriptor flag bits.
- **Important symbols/configuration:** Core casts are `to_ppc440spe_adma_chan()`, `to_ppc440spe_adma_device()`, and `tx_to_ppc440spe_adma_slot()`. Limits and IDs include `PPC440SPE_DMA0_ID`, `PPC440SPE_DMA1_ID`, `PPC440SPE_XOR_ID`, byte-count limits, `PPC440SPE_ADMA_THRESHOLD`, and `MQ0_CF2H_RXOR_BS_MASK`.
- **Dependencies:** Pulls in local hardware-layout headers `dma.h` and `xor.h`; structure fields are designed to mirror the DMAengine async_tx model and the engine-specific hardware descriptor formats.
- **Integration role:** `struct ppc440spe_adma_device` embeds `struct dma_device`; `struct ppc440spe_adma_chan` embeds `struct dma_chan`; `struct ppc440spe_adma_desc_slot` embeds `struct dma_async_tx_descriptor`. That layout is what lets the `.c` file bridge Linux DMAengine APIs to hardware descriptors.
- **Risks:** Descriptor flags are stored in a single `unsigned long` with many semantic overloads (`WXOR`, `RXOR`, `ZERO_P`, `ZERO_Q`, checks, interrupt, etc.), so correctness depends on consistent bit discipline. `reverse_flags[8]` and `rxor_cursor` imply nontrivial per-descriptor RXOR state that is easy to misuse.
- **Study notes:** The most important struct is `ppc440spe_adma_desc_slot`: it tracks physical/virtual descriptor storage, queue membership, group semantics, source/destination counts, RXOR bookkeeping, and completion-result storage.
