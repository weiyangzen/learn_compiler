# Research: sources/bpf-next/include/linux/eventfd.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/eventfd.h`
Kernel-side eventfd interface. It defines flag masks (`EFD_SHARED_FCNTL_FLAGS`, `EFD_FLAGS_SET`), opaque `eventfd_ctx`, and under `CONFIG_EVENTFD` declares reference lookup/get/put, signaling, wait-queue removal, and read helpers; without it, most entry points become `ERR_PTR(-ENOSYS)` or stubs. `eventfd_signal_allowed()` uses `current->in_eventfd` to prevent recursive signaling loops. Integration is with subsystems that expose wakeup/counter semantics to userspace or other kernel code. Risk is config-dependent behavior and refcount/lifetime correctness around fd/file/context translation.
