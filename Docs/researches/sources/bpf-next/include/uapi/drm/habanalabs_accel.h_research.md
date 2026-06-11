# Research: sources/bpf-next/include/uapi/drm/habanalabs_accel.h

Source group: `group-003862-cf87ed4f95d5`
Grouped report: `Docs/researches/groups/group-003862-cf87ed4f95d5_research.md`

## `sources/bpf-next/include/uapi/drm/habanalabs_accel.h`

- Purpose: very large accelerator UAPI for HabanaLabs devices, covering ASIC-specific queue/engine numbering, device info queries, command buffers, command submission/waiting, memory management, event/error reporting, attestation, and debug/profiling control.
- Important symbols/configuration: extensive enums for queue IDs (`goya_queue_id`, `gaudi_queue_id`, `gaudi2_queue_id`), engine IDs, PLL indices, device status, notifier event bitmasks, `HL_INFO_*` opcodes, and ioctl payload families (`hl_info_args`, `hl_cb_args`, `hl_cs_args`, `hl_wait_cs_args`, `hl_mem_args`, `hl_debug_args`).
- Dependencies/integration: includes `<drm/drm.h>` rather than local `"drm.h"`; all major operations are multiplexed through a few ioctl numbers (`DRM_IOCTL_HL_INFO`, `DRM_IOCTL_HL_CB`, `DRM_IOCTL_HL_CS`, `DRM_IOCTL_HL_WAIT_CS`, `DRM_IOCTL_HL_MEMORY`, `DRM_IOCTL_HL_DEBUG`).
- Integration role: this header is effectively the full userspace control plane for the accelerator driver. It mixes generic control objects with ASIC-specific ABI data that userspace must interpret correctly for the target generation.
- ABI design patterns: many unions keyed by opcode/flags, explicit reserved/pad fields, array-based user pointers, command submission split into restore/execute phases, and advanced CS modes for staged submission, encapsulated signals, engine commands, interrupts, and multi-CS waits.
- Risks: high semantic density and heavy flag overloading; many structures change meaning based on `op`/`flags`; queue/engine IDs are generation-specific; some fields are only valid on certain ASICs or flows; misuse of memory/CS flags can fundamentally alter kernel behavior.
- Study notes: read top-down by subsystem, not linearly: hardware identity/constants, info-query ABI, command buffer ABI, CS/wait ABI, memory ABI, then debug ABI. The comments are unusually important because they define when union members are valid and what assumptions differ across Goya/Gaudi/Gaudi2+.
