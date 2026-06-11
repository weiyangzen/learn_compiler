# Research: sources/bpf-next/include/uapi/drm/qaic_accel.h

Source group: `group-003864-246286aad3f5`
Grouped report: `Docs/researches/groups/group-003864-246286aad3f5_research.md`

## `sources/bpf-next/include/uapi/drm/qaic_accel.h`
- Purpose: Qualcomm AI accelerator DRM UAPI for management transactions, buffer creation/mmap, BO slicing, execution, waits, perf stats, and slice detach.
- Important symbols/configuration: `QAIC_TRANS_*` enumerates transaction message types for `qaic_manage_msg`; semaphore protocol is encoded by `struct qaic_sem` plus `QAIC_SEM_*` and `QAIC_SEM_INSYNCFENCE`/`QAIC_SEM_OUTSYNCFENCE`; ioctl IDs run from `DRM_QAIC_MANAGE` through `DRM_QAIC_DETACH_SLICE_BO`.
- Core ABI surface: variable-length transaction streams are passed out-of-line via `qaic_manage_msg.data`; BO execution is modeled through `qaic_execute`/`qaic_partial_execute_entry`; device buffer channels are identified by `dbc_id`; slicing metadata uses `qaic_attach_slice_hdr` plus an array of `qaic_attach_slice_entry`.
- Dependencies/integration: depends only on `drm.h` here, but assumes common kernel size macros (`SZ_4K`) and DRM ioctl encoding; integrates GEM BO handles with device addresses, doorbells, DMA directions, and device-side queue/channel assignment.
- Risks/study notes: several comments describe “must be 0” padding and field-range restrictions, but there are few explicit masks, so validation is ABI-critical. The manage-message format and slice/execution model are the main study targets because they define the command/control plane more than the simple BO ioctls do.
