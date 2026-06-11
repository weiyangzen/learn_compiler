# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/dma.c

Source group: `group-002834-8edc24685cab`
Grouped report: `Docs/researches/groups/group-002834-8edc24685cab_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/dma.c`
Purpose: DMA/ring/NAPI initialization and runtime control for MT7615/MT7622/MT7663 MMIO transports.

Important symbols/configuration:
- Queue setup splits by chip family: `mt7615_init_tx_queues()` vs `mt7622_init_tx_queues_multi()`.
- NAPI pollers `mt7615_poll_tx()` and `mt7615_poll_rx()` are PM-aware: they bail out and schedule wake work if firmware-owned power save blocks access.
- `mt7615_wait_pdma_busy()` uses chip-specific busy conditions for MT7615/7622 vs MT7663.
- DMA scheduler programming diverges in `mt7622_dma_sched_init()` and `mt7663_dma_sched_init()`.

Dependencies:
- mt76 DMA core (`../dma.h`) and Connac PM/IRQ helpers.
- Hardware register definitions and chip predicates from `mt7615.h`.

Integration role:
- Sits between transport probe and higher MAC/MCU logic; ring availability is prerequisite for firmware messaging and data path.
- `mt7615_dma_init()` wires TX/RX rings, NAPI, interrupt masks, then starts DMA.

Risks:
- Queue sizing differs by chip; wrong path selection would misprogram rings.
- Power-management interaction is central: pollers must not touch DMA state while firmware owns the device.
- The code mixes hard-coded “magic” setup values for WPDMA and scheduler registers; correctness depends on chip-specific knowledge not present here.

Study notes:
- Read `dma_init`, `dma_start`, and `dma_cleanup` together as the full lifecycle.
- Track `MT_MCUQ_FWDL` vs `MT_MCUQ_WM`; firmware download and runtime MCU traffic use different queues.
