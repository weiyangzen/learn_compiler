# Research: sources/bpf-next/drivers/net/wireless/intersil/p54/p54usb.h

Source group: `group-002824-759851a63809`
Grouped report: `Docs/researches/groups/group-002824-759851a63809_research.md`

## `sources/bpf-next/drivers/net/wireless/intersil/p54/p54usb.h`
- Purpose: transport-specific constants, register definitions, wire-format structs, and private state for the USB Prism54 driver.
- Important symbols: `net2280_tx_hdr`, `lm87_tx_hdr`, `net2280_reg_write/read`, `x2_header`, pipe constants (`P54U_PIPE_*`), `enum p54u_hw_type`, `struct p54u_priv`.
- Dependencies: includes `p54pci.h` for ISL38xx register definitions and `<linux/usb/net2280.h>` for bridge bit positions.
- Integration role: shared contract between `p54usb.c` and the rest of p54 common code; `p54u_priv.common` embeds `struct p54_common`.
- Risks: register constants and op-type encodings are firmware/bridge ABI. Packed structs and magic addresses (`P54U_DEV_BASE`, FIFO PCI addr) must match hardware exactly.
- Study notes: `P54U_FW_BLOCK` and `X2_SIGNATURE` are only relevant to the 3887 firmware upload framing.
