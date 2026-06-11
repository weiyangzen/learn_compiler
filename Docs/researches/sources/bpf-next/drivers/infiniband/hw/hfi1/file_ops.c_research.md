# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/file_ops.c

Source group: `group-001981-12cddfab4ddf`
Grouped report: `Docs/researches/groups/group-001981-12cddfab4ddf_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/file_ops.c`
- Purpose: userspace `/dev/hfi1_*` file-operations layer for verbs/PSM-style access. It owns open/close, ioctl command dispatch, `write_iter` SDMA submission, `poll`, and tokenized `mmap` of queues/registers/status pages.
- Important symbols/configuration: `hfi1_file_ops`; `enum mmap_types`; `HFI1_MMAP_TOKEN_*` packing macros and `HFI1_MMAP_MAGIC`; `hfi1_filedata` lifecycle through `hfi1_file_open()`, `assign_ctxt()`, `setup_base_ctxt()`, `complete_subctxt()`, `hfi1_file_close()`.
- Dependencies: uses `struct hfi1_devdata`, `struct hfi1_ctxtdata`, send-context helpers (`sc_alloc/sc_enable/sc_disable/sc_return_credits`), expected-receive helpers (`hfi1_user_exp_rcv_*`), user SDMA queue helpers, affinity helpers, and device event bitmaps from `hfi.h`/other local headers.
- Integration role: bridges kernel context allocation to userspace. `assign_ctxt()` either shares an existing base context or allocates a new one, `get_base_info()` returns mmap cookies for later `mmap()`, and poll/ioctl paths expose runtime control such as credit updates, TID programming, pkey setting, queue stop/start, and context reset.
- Risks: heavy concurrency around shared contexts (`in_use_ctxts`, `event_flags`, waitqueues, SRCU-protected SDMA queue pointers); `mmap()` has many special cases and size/permission checks that are easy to regress; `ctxt_reset()` explicitly trusts userspace to quiesce senders; subcontext completion depends on base-context event bits and wait/wakeup ordering.
- Study notes: trace the normal userspace sequence as `open -> ASSIGN_CTXT ioctl -> USER_INFO/CTXT_INFO ioctls -> mmap tokens -> poll/write/ioctl runtime -> close`. The mmap token scheme is central because userspace never gets raw kernel/PCI addresses directly.
