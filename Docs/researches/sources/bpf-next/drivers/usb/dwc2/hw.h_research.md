# Research: sources/bpf-next/drivers/usb/dwc2/hw.h

Source group: `group-003409-85fd72afa573`
Grouped report: `Docs/researches/groups/group-003409-85fd72afa573_research.md`

## `sources/bpf-next/drivers/usb/dwc2/hw.h`
- Purpose: authoritative hardware ABI header for DWC2 registers, bitfields, host/device mode offsets, FIFO sizing helpers, and descriptor-DMA layout.
- Important symbols: register bases such as `GINTSTS`, `HPRT0`, `HCCHAR()`, `HCINT()`, `HCTSIZ()`, `GHWCFG[1-4]`, `GGPIO`, `GUSBCFG`, `HCFG`; host interrupt/status bits like `HCINTMSK_*`, `GRXSTS_*`, `HPRT0_*`; FIFO size helpers `FIFOSIZE_*`; DMA descriptor struct `struct dwc2_dma_desc` with `HOST_DMA_*` and `DEV_DMA_*`.
- Configuration relevance: this file is shared across host/gadget/platform/params code and defines capability bits used for runtime feature detection, parameter validation, suspend/restore, and endian/mode decisions.
- Dependencies: pure macro/struct header consumed by `core.h` users. Relies on common kernel bit helpers like `BIT()` and `GENMASK()`.
- Integration role: every other visible DWC2 file in this group reads/writes MMIO through these constants. `params.c` interprets `GHWCFG*`; `platform.c` probes identity/version and suspend state; `hcd_intr.c` and `hcd_queue.c` build host-mode control flow around `GINTSTS`, `HAINT`, `HCINT`, `HCTSIZ`, `HFNUM`, and port bits.
- Risks: macro correctness is ABI-critical. A bad mask/shift silently corrupts register programming. Some names overlap semantically across host/device contexts (`GRXSTS_PKTSTS_*`, endpoint/frame aliases), so call-site context matters.
- Study notes: keep this open while reading the C files; the code is register-heavy and many behaviors only make sense once the exact bit semantics are visible.
