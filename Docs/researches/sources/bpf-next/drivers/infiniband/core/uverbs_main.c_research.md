# Research: sources/bpf-next/drivers/infiniband/core/uverbs_main.c

Source group: `group-001970-fafb697e9dbe`
Grouped report: `Docs/researches/groups/group-001970-fafb697e9dbe_research.md`

## `sources/bpf-next/drivers/infiniband/core/uverbs_main.c`
- Purpose: top-level character-device implementation for `/dev/infiniband/uverbs*`; handles module init/exit, device registration, open/close, legacy `write()` verbs path, ioctl dispatch, event FDs, and mmap/disassociation mechanics.
- Important symbols: `ib_uverbs_open()`/`ib_uverbs_close()` manage `ib_uverbs_file`; `ib_uverbs_write()` runs legacy write and write_ex handlers using `uverbs_api_write_method`; `ib_uverbs_event_read()` and related `*_poll`/`*_fasync` functions service async/completion event queues; `rdma_user_mmap_disassociate()` and `uverbs_user_mmap_disassociate()` revoke user mmaps safely.
- Dependencies/config: depends on `ib_client` registration, `cdev_device_add()`, `srcu` for device disassociation, per-file locking (`ucontext_lock`, `umap_lock`, `disassociation_lock`, `hw_destroy_rwsem`), and driver ops like `alloc_ucontext`, `mmap`, `query_ucontext`, `destroy_*`.
- Integration role: this is the lifetime/transport shell around the uverbs API tree. `uverbs_fops` and `uverbs_mmap_fops` expose both legacy write-based verbs and new ioctl-based verbs to userspace, while sysfs/class plumbing publishes device nodes and ABI version.
- Risks: complex teardown ordering around device removal, open files, mmaps, async event delivery, and module refs; `ib_uverbs_write()` contains legacy ABI compatibility special-casing and mixed core/provider udata slicing that is easy to regress.
- Study notes: read this alongside `uverbs_uapi.c` and `uverbs_ioctl.c`: `write()` serves old command-number APIs, ioctl serves attr-based APIs, and both share `uverbs_attr_bundle`/driver udata patterns.
