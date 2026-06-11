# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2800usb.c

Source group: `group-002851-ef5272f6c5c8`
Grouped report: `Docs/researches/groups/group-002851-ef5272f6c5c8_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2800usb.c`
- Purpose: USB transport frontend implementing RT2800-specific queue control, descriptor layout, firmware loading, TX status retrieval, RX descriptor parsing, and USB device binding.
- Important symbols: `rt2800usb_tx_sta_fifo_read_completed`, `rt2800usb_async_read_tx_status`, `rt2800usb_autorun_detect`, `rt2800usb_write_firmware`, `rt2800usb_fill_rxdone`, `rt2800usb_queue_init`, and the large `usb_device_id` table.
- Dependencies: USB register/vendor request helpers from `rt2x00usb.h`, USB-specific descriptor definitions from `rt2800usb.h`, generic RT2800 shared code, mac80211, workqueue/hrtimer/kfifo core services.
- Integration role: provides the non-MMIO transport personality; unlike PCI/MMIO it has no IRQ/tasklet layer and instead polls TX status asynchronously via vendor reads and hrtimers.
- Risks: TX status processing is concurrency-heavy around `TX_STATUS_READING`; comments call out a race window explicitly. RX parsing depends on mixed inline descriptor layout (`RXINFO | RXWI | frame | RXD | USB pad`), so size or alignment mistakes can corrupt frame interpretation.
- Study notes: USB TX descriptors are split into `TXINFO` plus `TXWI`; beacon TXWI placement differs from normal TX. AutoRun detection changes firmware behavior and even clears `REQUIRE_FIRMWARE`.
