# Research: sources/bpf-next/drivers/usb/gadget/function/u_fs.h

Source group: `group-003419-01d006609f43`
Grouped report: `Docs/researches/groups/group-003419-01d006609f43_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/u_fs.h`
- Purpose: shared internal definitions for FunctionFS gadget support.
- Key symbols: `struct ffs_dev` tracks a named FunctionFS instance and its readiness/mount state; `enum ffs_state` and `enum ffs_setup_state` define lifecycle and control-request handling states; `struct ffs_data` is the main runtime with gadget pointer, endpoint-zero request/completion, descriptor/string storage, event queue, epfile array, wait queues, flags, and mount permissions; `struct f_fs_opts` wraps the function instance.
- Dependencies: USB composite framework, lists, mutexes/spinlocks, workqueues, refcounting, eventfd, VFS/superblock types.
- Integration role: this header is the state model shared by FunctionFS code paths that accept descriptors from userspace and expose gadget endpoints as files.
- Risks: state machine complexity is high; several comments call out synchronization requirements and possible races around setup requests and descriptor readiness. Visible fields like `raw_descs`/`stringtabs` demand strict ownership discipline.
- Study notes: `FFS_DEACTIVATED` is a special “visible but non-functional” state gated by `no_disconnect`; this is a notable behavior difference from fully closing the function.
