# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_smi_events.h

Source group: `group-001373-00f96d5ec406`
Grouped report: `Docs/researches/groups/group-001373-00f96d5ec406_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_smi_events.h`
Purpose: public internal header for KFD SMI event entry points.

Important symbols/configuration:
- Declares `kfd_smi_event_open` plus all event producer helpers used by reset, VM fault, SVM migration/page-fault, queue, unmap, and process lifecycle code.
- Forward-declares `struct amdgpu_reset_context`.

Dependencies:
- Relies on KFD/AMDGPU types such as `struct kfd_node`, `struct kfd_process_device`, `ktime_t`, and `struct mm_struct`.

Integration role:
- Defines the narrow API boundary between event producers elsewhere in KFD and the event transport implementation in `kfd_smi_events.c`.

Risks:
- No inline docs here; callers must know semantic details such as whether `pid==0` means broadcast filtering is bypassed.

Study notes:
- Use this as the index of which subsystems emit SMI notifications; it closely mirrors the event surface exposed to userspace.
