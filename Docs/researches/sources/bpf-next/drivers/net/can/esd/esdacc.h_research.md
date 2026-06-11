# Research: sources/bpf-next/drivers/net/can/esd/esdacc.h

Source group: `group-002355-1b17ace6d631`
Grouped report: `Docs/researches/groups/group-002355-1b17ace6d631_research.md`

## `sources/bpf-next/drivers/net/can/esd/esdacc.h`
esdACC hardware ABI header: register offsets, feature bits, bittiming field layouts, DMA message formats, core/overview structures, and inline big-endian accessor helpers. Important definitions are `struct acc_ov`, `struct acc_core`, `struct acc_bmfifo`, the `union acc_bmmsg` family with `static_assert(sizeof(...) == ACC_CORE_DMAMSG_SIZE)`, and inline helpers like `acc_read32()` / `acc_ov_write32()`. Integration role is critical: both PCI wrapper and controller logic share this exact binary contract for MMIO and DMA message decoding. Study note: message structs are deliberately natural-aligned without `__packed`, and the static assertion guards the 32-byte DMA ABI.
