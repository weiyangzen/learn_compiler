# Research: sources/bpf-next/drivers/misc/ibmvmc.c

Source group: `group-002305-c381ad6b654a`
Grouped report: `Docs/researches/groups/group-002305-c381ad6b654a_research.md`

## `sources/bpf-next/drivers/misc/ibmvmc.c`
- Purpose: IBM Power virtual management channel driver exposing a misc char device (`ibmvmc`) and a VIO-backed CRQ/RDMA transport to PHYP/HMC.
- Important symbols:
  - Global singleton state: `ibmvmc`, `hmcs[]`, `ibmvmc_adapter`.
  - Hypervisor calls: `h_copy_rdma()`, `h_free_crq()`, `h_request_vmc()`.
  - CRQ lifecycle: `ibmvmc_init_crq_queue()`, `ibmvmc_reset_crq_queue()`, `ibmvmc_release_crq_queue()`, `ibmvmc_task()`.
  - User API: `ibmvmc_open/read/write/poll/ioctl`, with ioctls `VMC_IOCTL_SETHMCID`, `VMC_IOCTL_QUERY`, `VMC_IOCTL_REQUESTVMC`.
  - Session/buffer flow: `ibmvmc_setup_hmc()`, `ibmvmc_send_open()`, `ibmvmc_send_msg()`, `ibmvmc_recv_msg()`, `ibmvmc_return_hmc()`.
- Dependencies/integration:
  - Depends on PowerPC VIO and PLPAR hypervisor interfaces (`plpar_hcall*`, `H_*`, `vio_*`).
  - Uses definitions from `ibmvmc.h` for CRQ layouts, state machines, buffer/session structs, and ioctl/message constants.
  - Registers both a misc device for user space and a `vio_driver` for the underlying transport.
- Risks:
  - Heavy reliance on global singleton state means only one adapter/driver instance is effectively modeled.
  - Concurrency is subtle: buffer ownership/free state is shared across tasklet, reset kthread, IRQ, and file ops; correctness depends on disciplined locking and DMA barriers.
  - Some helper paths scan or mutate buffer state with limited locking coverage, so this code is sensitive to races and reset timing.
  - Reset logic intentionally tears down all HMC sessions on transport faults; user-visible `-EIO/-EBUSY/-EBADFD` behavior can appear during partner resets.
- Study notes:
  - Read the code as two layered state machines: driver-wide CRQ init/capabilities/reset, then per-HMC open/ready/close.
  - Buffer direction/ownership matters: `VMC_BUF_OWNER_ALPHA` means local partition can use it; `VMC_BUF_OWNER_HV` means hypervisor owns it.
  - The critical transport pattern is RDMA first, then CRQ signal.
