# Research: sources/bpf-next/drivers/usb/phy/phy-fsl-usb.h

Source group: `group-003448-064503fa2656`
Grouped report: `Docs/researches/groups/group-003448-064503fa2656_research.md`

## `sources/bpf-next/drivers/usb/phy/phy-fsl-usb.h`
- Purpose: hardware register/bitfield definitions and private data structures for the Freescale OTG driver.
- Important symbols: `struct usb_dr_mmap`, `struct fsl_otg_timer`, `struct fsl_otg`, OTG timing constants (`TA_*`, `TB_*`), controller/OTG register bit masks.
- Dependencies: paired tightly with `phy-fsl-usb.c` and OTG FSM framework.
- Integration role: defines the MMIO ABI and the private OTG object layout used by the implementation file.
- Risks: timing constants and register macros are protocol-critical; misuse would affect real OTG negotiation. `otg_timer_initializer()` allocates dynamic timer objects and is used widely in the C file.
- Study notes: the header is dense but organized by register group first, then timing constants, then private structs.
