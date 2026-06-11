# Research: sources/bpf-next/drivers/infiniband/hw/efa/efa_regs_defs.h

Source group: `group-001978-0f6dd19c8e30`
Grouped report: `Docs/researches/groups/group-001978-0f6dd19c8e30_research.md`

## `sources/bpf-next/drivers/infiniband/hw/efa/efa_regs_defs.h`
This header is the raw MMIO register map and bitfield catalog for EFA. It defines reset reasons, register offsets like `EFA_REGS_DEV_CTL_OFF` and `EFA_REGS_MMIO_REG_READ_OFF`, and masks used to decode version/caps/admin queue/device status/equeue doorbells. Its integration role is foundational for lower MMIO helpers elsewhere in the driver; risk is straightforward ABI fragility because these are hardcoded hardware contracts with no type-safe wrapper in this file.
