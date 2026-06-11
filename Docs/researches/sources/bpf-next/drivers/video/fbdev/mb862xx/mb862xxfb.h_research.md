# Research: sources/bpf-next/drivers/video/fbdev/mb862xx/mb862xxfb.h

Source group: `group-003488-150030b6da1d`
Grouped report: `Docs/researches/groups/group-003488-150030b6da1d_research.md`

## `sources/bpf-next/drivers/video/fbdev/mb862xx/mb862xxfb.h`
Defines the driver-private ABI: userspace ioctls for layer-1 capture/overlay control, chip IDs and `enum gdctype`, per-board mode data, the large `mb862xxfb_par` state struct, and helper macros `inreg`/`outreg`/`pack`. It integrates the whole MB862xx subtree by tying fbdev state, PCI/platform resources, MMIO windows, I2C adapter state, and capture-layer configuration together; study note: the register macros rely on fields like `par->disp`/`par->i2c`, so understanding pointer setup in probe paths is critical.
