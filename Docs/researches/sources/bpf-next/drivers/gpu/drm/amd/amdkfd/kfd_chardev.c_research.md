# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_chardev.c

Source group: `group-001369-e7a37aec2839`
Grouped report: `Docs/researches/groups/group-001369-e7a37aec2839_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_chardev.c`
Purpose: implements `/dev/kfd` lifecycle, `mmap`, and the bulk of the KFD userspace ABI via ioctl handlers. It is the main bridge from `uapi/linux/kfd_ioctl.h` into process, queue, memory, event, SVM, CRIU, and debugging subsystems.

Important symbols/configuration:
- `kfd_fops`, `kfd_chardev_init`, `kfd_chardev_exit`, `kfd_open`, `kfd_release`, `kfd_mmap`.
- `AMDKFD_IOCTL_DEF`, `AMDKFD_IOCTL_DEF_V`, and `amdkfd_ioctls[]` define the ioctl dispatch table and per-command flags/validation.
- `kfd_ioctl` centralizes ABI size handling, compat checks, capability checks for checkpoint/restore, user copy, and optional validator invocation.
- Queue path: `set_queue_properties_from_user`, `kfd_ioctl_create_queue`, `destroy/update/set_cu_mask/get_queue_wave_state`.
- Memory path: `alloc/free/map/unmap_memory_*`, `get_available_memory`, `acquire_vm`, dma-buf import/export.
- Process-wide features: events, SVM/XNACK, CRIU checkpoint/restore, runtime enable, debug trap control, secondary process creation.

Dependencies:
- KFD core/process state from `kfd_priv.h`.
- Queue/device managers: `kfd_device_queue_manager.h`, PQM/DQM helpers.
- AMDGPU interop: `amdgpu_amdkfd.h`, `amdgpu_dma_buf.h`.
- SVM and debug/event plumbing: `kfd_svm.h`, `kfd_smi_events.h`, `kfd_debug.h`.
- Linux VFS, mm, dma-buf, ptrace, compat, capability, and usercopy APIs.

Integration role:
- Owns process attachment to the char device: `open` creates a `kfd_process`, `release` tears it down.
- Converts opaque user ABI into internal `kfd_process_device`, `queue_properties`, `kgd_mem`, and CRIU/debug state transitions.
- Encodes KFD-specific mmap offsets (`DOORBELL`, `EVENTS`, `RESERVED_MEM`, `MMIO`) for later `mmap` decoding.
- Enforces important policy gates: 32-bit userspace rejection, same-process FD usage, `CAP_CHECKPOINT_RESTORE`/`CAP_SYS_ADMIN`, non-primary-process restrictions for USERPTR/SVM/debug.

Risks:
- Heavy lock and lifetime coupling around `p->mutex`, `event_mutex`, SVM locks, fd refs, and process refs; changes here can easily deadlock or leak objects.
- Many ioctls support partial progress (`n_success` in map/unmap, staged CRIU restore); callers must handle restart semantics correctly.
- Validation is uneven: some handlers have strong `access_ok`/size checks, others rely on lower layers after copying pointers/handles.
- CRIU logic intentionally delays BO private-data handling and fd installation to avoid leaks; reordering this flow is risky.
- `kfd_ioctl` trusts the static table for ABI sizes and command rewriting; any mismatch with UAPI struct definitions is ABI-sensitive.

Study notes:
- Read it as layers: char-dev setup, generic ioctl dispatcher, then feature clusters.
- The dispatch table is the quickest map of supported ABI surface.
- `kfd_mmap` and `args->mmap_offset` conventions are tightly coupled to allocation ioctls and userspace expectations.
