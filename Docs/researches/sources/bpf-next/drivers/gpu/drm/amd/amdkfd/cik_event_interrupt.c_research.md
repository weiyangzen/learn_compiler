# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/cik_event_interrupt.c

Source group: `group-001367-c8fa83507eb0`
Grouped report: `Docs/researches/groups/group-001367-c8fa83507eb0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/cik_event_interrupt.c`

- Purpose: CIK-era KFD interrupt classifier and deferred work handler.
- Important symbols: `cik_event_interrupt_isr` filters/patches IH entries; `cik_event_interrupt_wq` converts accepted interrupts into KFD event notifications or VM-fault handling; `event_interrupt_class_cik` publishes the ISR/workqueue pair. The Hawaii-specific workaround reconstructs VMID/PASID because hardware/firmware did not write them into the ring entry.
- Dependencies: uses KFD core (`kfd_signal_event_interrupt`, `kfd_signal_hw_exception_event`, `kfd_signal_vm_fault_event`, `kfd_lookup_process_by_pasid`, `kfd_evict_process_device`), KGD callbacks in `dev->kfd2kgd`, AMDKFD GPUVM fault extraction, and SMI fault accounting.
- Integration role: bridges raw IH ring entries into KFD process-level notifications. It is where VMID/PASID ownership checks happen before higher-level KFD event processing.
- Risks: PASID/VMID extraction is bit-packed and hardware-specific; ignoring `pasid == 0` avoids false ownership but can hide firmware issues; VM faults can trigger process eviction unless `amdgpu_no_queue_eviction_on_vm_fault` disables that path; the Hawaii patch path depends on callback correctness.
- Study notes: understand this file as a two-stage filter: ISR accepts only KFD-owned interrupts, then workqueue code performs expensive signaling/eviction. The Hawaii path is the standout generation quirk.
