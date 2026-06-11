# Research: sources/bpf-next/drivers/usb/musb/musb_regs.h

Source group: `group-003447-8ba81bf3327d`
Grouped report: `Docs/researches/groups/group-003447-8ba81bf3327d_research.md`

## `sources/bpf-next/drivers/usb/musb/musb_regs.h`
- Purpose: register offsets, bit definitions, WZC masks, test-mode constants, FIFO sizing constants, and helper accessors for busctl/multipoint registers.
- Important symbols: `MUSB_POWER_*`, `MUSB_DEVCTL_*`, `MUSB_CSR0_*`, `MUSB_TXCSR_*`, `MUSB_RXCSR_*`, `MUSB_CONFIGDATA_*`, register offsets like `MUSB_TXCSR`, `MUSB_RXCSR`, `MUSB_DEVCTL`, plus helpers such as `musb_read_configdata()` and `musb_write_{tx,rx}{fun,hub}addr/port()`.
- Dependencies: includes `tusb6010.h` and assumes `musb->io.busctl_offset()` plus generic `musb_readb/writeb`.
- Integration role: core ABI between the common driver and hardware; nearly every host/gadget/platform file depends on these definitions.
- Risks: several bits have mode-specific meanings; WZC masks are critical for safe register writes; some helpers intentionally write through indexed or platform-remapped accessors, so misuse can silently corrupt unrelated endpoints.
- Study notes: keep this open while reading transfer code; many “we must clear X before Y” comments in other files only make sense with these bit definitions.
