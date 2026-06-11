# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/init.c

Source group: `group-001981-12cddfab4ddf`
Grouped report: `Docs/researches/groups/group-001981-12cddfab4ddf_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/init.c`
- Purpose: module/probe lifecycle, device allocation, context allocation, receive/eager-buffer setup, workqueue creation, init/shutdown flows, and cleanup.
- Important symbols/configuration: module params `num_user_contexts`, `krcvqs`, `rcvarr_split`, `eager_buffer_size`, `rcvhdrcnt`, `hdrq_entsize`, `user_credit_return_threshold`; XArray `hfi1_dev_table`; init paths `hfi1_alloc_devdata()`, `hfi1_init()`, `init_one()`, `remove_one()`, `shutdown_device()`.
- Dependencies: PCI driver core, RDMA VT device allocator, per-cpu counters, DMA coherent memory, send-context helpers, receive/TID helpers, workqueue and timer subsystems, QSFP/PCIe/SDMA/IB registration helpers from other HFI1 files.
- Integration role: builds the runtime object graph used everywhere else. `hfi1_create_ctxtdata()` computes receive-array partitioning per context, `hfi1_create_rcvhdrq()` allocates DMA header/tail memory, `hfi1_setup_eagerbufs()` allocates and programs eager TIDs, and `hfi1_init()` enables contexts/interrupts/link bring-up after lower-level PCIe/device initialization.
- Risks: resource ownership is layered and cleanup-sensitive; probe error paths must unwind partially initialized hardware/software state; eager-buffer allocation can dynamically repartition previously allocated buffers after allocation failure, which is subtle; `dd->events` and `dd->status` are allocated in `hfi1_init()` without a visible `reinit` guard, so repeated reinit behavior depends on broader call patterns.
- Study notes: for context lifecycle, follow `hfi1_create_kctxts() -> hfi1_create_ctxtdata() -> hfi1_create_rcvhdrq() -> hfi1_setup_eagerbufs()`. For full device startup, follow `init_one() -> hfi1_pcie_init() -> hfi1_init_dd() -> hfi1_init() -> hfi1_register_ib_device()`.
