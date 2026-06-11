# Research: sources/bpf-next/drivers/virt/acrn/ioreq.c

Source group: `group-003507-8592bf6147fe`
Grouped report: `Docs/researches/groups/group-003507-8592bf6147fe_research.md`

## `sources/bpf-next/drivers/virt/acrn/ioreq.c`
- Purpose: core ACRN I/O request pipeline. It pins the shared I/O request buffer, dispatches pending per-vCPU requests from hypervisor to matching clients, handles some PCI config PIO locally, and completes requests back to the hypervisor.
- Important symbols: `acrn_ioreq_client_create/destroy()`, `acrn_ioreq_dispatch()`, `ioreq_task()`, `acrn_ioreq_range_add/del()`, `handle_cf8cfc()`, `acrn_ioreq_init/deinit()`. Synchronization relies on `smp_store_release()/smp_load_acquire()`, client `ioreqs_map`, `ioreq_clients_lock`, per-client `range_lock`, waitqueues, and ordered workqueue `ioreq_wq`.
- Dependencies/integration: uses ACRN hypercalls `hcall_notify_req_finish()` and `hcall_set_ioreq_buffer()`, global `acrn_vm_list`, interrupt registration helpers, and per-VM client/default-client state from `acrn_drv.h`.
- Risks: `ioreq_dispatcher()` breaks on first `vm` with `!vm->ioreq_buf`, which assumes later list entries do not exist or are irrelevant; range matching is linear over clients and ranges; `acrn_in_range()` adds address+size-1 without obvious overflow guard; client teardown pauses global dispatch, so destruction is globally intrusive.
- Study notes: follow the state machine `PENDING -> PROCESSING -> COMPLETE`, the split between default userspace client vs kernel-thread clients, and the special reset path via `ACRN_VM_FLAG_CLEARING_IOREQ`.
