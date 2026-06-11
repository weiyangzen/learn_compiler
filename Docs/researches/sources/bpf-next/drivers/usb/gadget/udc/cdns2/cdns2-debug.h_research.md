# Research: sources/bpf-next/drivers/usb/gadget/udc/cdns2/cdns2-debug.h

Source group: `group-003423-c0a6aeb18bf6`
Grouped report: `Docs/researches/groups/group-003423-c0a6aeb18bf6_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/cdns2/cdns2-debug.h`
- Purpose: inline string-formatting helpers for tracing/debugging Cadence USBHS interrupts and TRB rings.
- Important symbols: `cdns2_decode_usb_irq`, `cdns2_decode_dma_irq`, `cdns2_decode_epx_irq`, `cdns2_decode_ep0_irq`, `cdns2_raw_ring`, `cdns2_decode_trb`, `cdns2_trb_type_string`.
- Dependencies: Cadence register/TRB macros and endpoint/ring types from other cdns2 headers.
- Integration role: assists diagnostics without changing functional paths; decodes raw IRQ bits, TRB contents, and whole transfer rings into readable strings.
- Risks: formatted output may truncate; helper assumes `TRBS_PER_SEGMENT <= 40` for full ring dumps.
- Study notes: good reference for understanding the Cadence TRB format and interrupt vocabulary.
