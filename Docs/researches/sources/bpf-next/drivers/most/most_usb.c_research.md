# Research: sources/bpf-next/drivers/most/most_usb.c

Source group: `group-002329-5653e71b596f`
Grouped report: `Docs/researches/groups/group-002329-5653e71b596f_research.md`

## `sources/bpf-next/drivers/most/most_usb.c`
Purpose: USB hardware-dependent MOST driver. It exposes USB endpoints as a `most_interface`, translates MBO enqueue/dequeue into bulk URBs, handles hardware-specific stream padding, and offers DRCI register access via sysfs for supported INIC devices.

Important symbols/configuration: `struct most_dev` is the central per-interface object holding endpoint metadata, channel config/caps, URB anchors, health flags, DCI device, and network-info polling state. `get_stream_frame_size()` and `padding_active[]` implement USB padding mode for `MOST_CH_SYNC` and some `MOST_CH_ISOC` cases. `hdm_enqueue()` builds bulk URBs and uses coherent DMA (`hdm_dma_alloc/free`). `hdm_configure_channel()` normalizes `buffer_size`, computes `extra_len`, and enables sync endpoints for async channels. Sysfs attributes (`ni_state`, `packet_bandwidth`, `mep_*`, `arb_*`, `sync_ep`) are backed by `drci_rd_reg()`/`drci_wr_reg()`.

Dependencies: USB core, MOST interface registration, workqueues/timers, DMA-coherent buffers, sysfs/device model, endpoint descriptors from the active USB alternate setting.

Integration role: `hdm_probe()` enumerates endpoints into MOST channel capabilities, registers the interface with MOST core, and conditionally creates a child DCI sysfs device. Runtime data transfer flows through `hdm_enqueue()` and completion handlers `hdm_write_completion()` / `hdm_read_completion()`. `hdm_request_netinfo()` starts periodic DRCI polling for link/MAC delivery.

Risks: padding logic mutates `mbo->buffer_length` / `processed_length` in place and depends on exact frame-size math; error recovery uses per-channel health flags plus deferred `usb_clear_halt`, so stale channel state can block traffic; `wq_netinfo()` dereferences `mdev->usb_device` from work context, relying on disconnect ordering and timer/work cancellation to avoid use-after-free; async RX halt recovery assumes the USB async interface always has exactly two endpoints.

Study notes: the key split is control-plane setup in `hdm_probe()/hdm_configure_channel()` versus fast path in `hdm_enqueue()` and URB completions. For behavior differences, compare async vs sync/isoc channels and watch where `padding_active` flips transfer sizing.
