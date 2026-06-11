# Research: sources/bpf-next/drivers/usb/musb/musb_io.h

Source group: `group-003447-8ba81bf3327d`
Grouped report: `Docs/researches/groups/group-003447-8ba81bf3327d_research.md`

## `sources/bpf-next/drivers/usb/musb/musb_io.h`
- Purpose: abstracts register-layout and FIFO/toggle operations behind platform-provided I/O callbacks.
- Important symbols: `struct musb_io` carries endpoint/fifo/busctl offset calculators, FIFO accessors, endpoint selector, and toggle helpers; `musb_ep_select` macro dispatches through `musb->io.ep_select`; global function pointers `musb_readb/writeb/readw/writew/...` are the generic register-access entry points.
- Dependencies: `linux/io.h`, forward declarations from core/host code.
- Integration role: lets the common driver work across normal indexed MUSB layouts and glue layers with remapped registers such as sunxi.
- Risks: the global read/write function-pointer model means wrong initialization affects the whole driver instance; offset helpers must match each platform’s register map exactly.
- Study notes: pair this with `musb_regs.h` and a glue file like `sunxi.c` to see how platform-specific layouts are normalized.
