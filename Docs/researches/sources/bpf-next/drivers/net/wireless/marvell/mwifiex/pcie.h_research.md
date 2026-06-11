# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/pcie.h

Source group: `group-002829-371b2817acf4`
Grouped report: `Docs/researches/groups/group-002829-371b2817acf4_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/pcie.h`
- Purpose: PCIe transport header defining firmware names, PCI IDs, register offsets, interrupt bits, descriptor formats, per-chip register layout, and the `pcie_service_card` runtime state container.
- Important symbols/configuration: firmware path constants like `PCIE8766_DEFAULT_FW_NAME` and `PCIEUSB8997_FW_NAME_V4`; BAR2 scratch/interrupt register offsets; ring constants such as `MWIFIEX_MAX_TXRX_BD`, `MWIFIEX_MAX_EVT_BD`, and descriptor flag bits including rollover/start markers.
- Core structs: `mwifiex_pcie_card_reg` abstracts chip-specific register and ring encoding; `mwifiex_pcie_device` groups runtime capabilities; descriptor structs (`mwifiex_evt_buf_desc`, `mwifiex_pcie_buf_desc`, `mwifiex_pfu_buf_desc`) describe DMA ABI visible to firmware; `pcie_service_card` stores mapped BARs, DMA ring state, IRQ context, work flags, reset state, and quirk flags.
- Integration role: this header is the contract between PCIe transport code, quirk handling, and the rest of `mwifiex`; inline helpers `mwifiex_pcie_txbd_empty()` and `mwifiex_pcie_txbd_not_full()` encode chip-specific full/empty semantics used in the hot TX path.
- Dependencies: Linux PCI/completion/interrupt headers plus mwifiex core types from `decl.h` and `main.h`.
- Risks: many fields are effectively firmware ABI, so even small constant/layout changes can break transport; the inline queue-state logic differs between 8766 and 8897/8997 and is easy to misunderstand during debugging.
- Study notes: read this first when analyzing `pcie.c`; most “magic” register offsets, rollover bits, and ring behaviors are centralized here.
