# Research: sources/bpf-next/drivers/infiniband/hw/irdma/main.h

Source group: `group-001992-f070c0bc963d`
Grouped report: `Docs/researches/groups/group-001992-f070c0bc963d_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/main.h`
- Purpose: master internal header for the Linux driver half: includes subsystem headers, driver constants, init-state enum, major runtime structs (`irdma_pci_f`, `irdma_device`, queue wrappers), and many helper prototypes.
- Important symbols: `enum init_completion_state` controls unwind sequencing; `struct irdma_pci_f` aggregates almost all control-plane state; `struct irdma_device` is the IB-facing runtime object; `irdma_alloc_rsrc()` / `irdma_free_rsrc()` are inline bitmap allocators.
- Dependencies: includes nearly every local header plus RDMA/net/kernel headers; all C files in this subset depend on it directly or indirectly.
- Integration role: canonical ownership/model definition for the driver. Many fields established here are filled by generation-specific `*_if.c` and consumed by generic `hw.c`.
- Risks/study notes: `irdma_pci_f` is large and spans both control-plane and runtime ownership, so understanding lifetime requires tracking `init_state`, `iwdev`, and gen-specific setup paths. Resource bitmaps and table pointers are colocated in one `mem_rsrc` allocation, making layout functions like `irdma_set_hw_rsrc()` important.
