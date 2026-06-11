# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/chip.h

Source group: `group-001980-4cecfae3f60f`
Grouped report: `Docs/researches/groups/group-001980-4cecfae3f60f_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/chip.h`
- Purpose: central HFI1 chip-facing contract. It defines hardware sizes, interrupt/source numbering, link/firmware states, counter indexes, resource flags, and the prototypes/inlines used to read/write CSRs and drive link, firmware, and interrupt handling.
- Important symbols: geometry constants like `RXE_NUM_CONTEXTS`, `TXE_NUM_SDMA_ENGINES`, `MAX_EAGER_BUFFER`; PBC/RHF-adjacent bitfields such as `PBC_*`, credit-return masks, link-state values (`LSTATE_*`, `PLS_*`), 8051 command IDs (`HCMD_*`, `HREQ_*`), resource bits (`CR_SBUS`, `CR_EPROM`, `CR_I2C1/2`), and the very large `enum` spaces for device/port counters.
- Dependencies: pulls register addresses and masks from `chip_registers.h`; most APIs are typed on `struct hfi1_devdata`, `hfi1_pportdata`, `hfi1_ctxtdata`, `send_context`, `work_struct`, and Linux IRQ types, so this header sits between low-level MMIO and the rest of the driver.
- Integration role: almost every implementation file in this driver family will consume these constants or prototypes. The inline CSR helpers encode the layout split between kernel-context CSRs (`0x100` stride) and user-mappable context CSRs (`0x1000` stride), which is a key ABI/hardware-layout detail.
- Risks: this file is the single source of many hardware invariants, so any mismatch with real silicon or `chip_registers.h` causes silent MMIO corruption. The huge counter enums are effectively ABI-by-index for stats readers; reordering would break consumers.
- Study notes: follow `read_csr`/`write_csr`, `create_pbc()`, `read_*_cntr()`, and interrupt setup functions in their `.c` files next; the enum ordering matters more than the names alone.
