# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/hfi.h

Source group: `group-001981-12cddfab4ddf`
Grouped report: `Docs/researches/groups/group-001981-12cddfab4ddf_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/hfi.h`
- Purpose: primary internal driver header defining core structs, flags, inline helpers, device/context/port state, packet-format helpers, capability macros, and cross-file function prototypes.
- Important symbols/configuration: `struct hfi1_devdata`, `struct hfi1_pportdata`, `struct hfi1_ctxtdata`, `struct hfi1_filedata`; capability macros `HFI1_CAP_*`; receive-control bitmask constants `HFI1_RCVCTRL_*`; context event bits `HFI1_CTXT_*`; many inline helpers for packet parsing, pkey checking, tail/head handling, J_KEY generation, and rate calculations.
- Dependencies: Linux PCI/DMA/fs/workqueue/refcount/RCU infrastructure, RDMA core headers, chip register definitions, and many local subsystem headers (`pio.h`, `chip.h`, `qsfp.h`, `affinity.h`, `msix.h`, etc.).
- Integration role: this is the shared ABI within the driver implementation. Files in this subset rely on it for object layout, ownership rules, capability masking, event semantics, and prototypes such as `hfi1_create_rcvhdrq()`, `handle_user_interrupt()`, `load_firmware()`-related helpers, and `/dev` creation.
- Risks: large struct surface means layout/locking assumptions are distributed across many files; capability flags are split into kernel/user/misc bit domains and are easy to misread; several helpers encode hardware protocol details inline, so “small” edits can affect data-path or userspace mmap semantics.
- Study notes: read this as the map for the rest of the subset. `hfi1_ctxtdata` explains most file-ops/init/intr behavior, while `hfi1_devdata` explains firmware/resource/init interactions. The inline helpers around pkeys, packet type selection, and receive tail logic are especially important for reasoning about fast paths.
