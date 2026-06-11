# Research: sources/bpf-next/drivers/fwctl/main.c

Source group: `group-001304-ca21238ba8ae`
Grouped report: `Docs/researches/groups/group-001304-ca21238ba8ae_research.md`

## `sources/bpf-next/drivers/fwctl/main.c`
Purpose: core `fwctl` character-device framework that allocates `/dev/fwctl/fwctlN`, tracks open contexts, copies ioctl payloads, and dispatches vendor RPC/info operations.

Important symbols: `struct fwctl_ucmd` bundles per-ioctl state; `fwctl_cmd_info()` returns generic + driver-specific info blobs; `fwctl_cmd_rpc()` enforces `MAX_RPC_LEN`, gates scopes, taints the kernel on write-level access, copies input/output buffers, and invokes `fwctl->ops->fw_rpc()`. Lifetime and hot-unplug behavior are centered on `fwctl_register()`, `fwctl_unregister()`, `registration_lock`, `uctx_list`, `fwctl_fops_open()`, and `fwctl_fops_release()`.

Dependencies/integration: depends on `<linux/fwctl.h>` and UAPI ioctls from `<uapi/fwctl/fwctl.h>`. Vendor drivers allocate devices with `fwctl_alloc_device(...)`, fill `struct fwctl_ops`, register them, and import exported namespace symbols.

Risks/study notes: capability policy is coarse but deliberate: `FWCTL_RPC_DEBUG_WRITE_FULL` requires `CAP_SYS_RAWIO`; both debug-write scopes taint the kernel once via `add_taint(TAINT_FWCTL, ...)`. Unregister semantics are unusual but important: open FDs stay open, per-open driver contexts are forcibly destroyed, and future ops return `-ENODEV`.
