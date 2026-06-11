# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_events.h

Source group: `group-001370-222100209a5e`
Grouped report: `Docs/researches/groups/group-001370-222100209a5e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_events.h`
- Purpose: declares the public event model and constants used by KFD event producers/consumers.
- Important symbols: `struct kfd_event`, `KFD_FIRST_NONSIGNAL_EVENT_ID`, `KFD_LAST_NONSIGNAL_EVENT_ID`, `UNSIGNALED_EVENT_SLOT`, event-type constants, timeout constants, and `kfd_signal_event_interrupt`.
- Dependencies/configuration: depends on `kfd_priv.h` and the UAPI `kfd_ioctl.h`; the layout directly reflects what `kfd_events.c` manipulates under RCU and spinlocks.
- Integration role: shared definition layer between the event engine, queue/reset code, and any other code that needs to signal KFD events.
- Risks: `struct kfd_event` combines common event state and type-specific exception payloads in one object, so callers must respect `type` when reading/writing the union.
- Study notes: note the split ID space: low IDs match signal-page slots, high IDs are for non-signal events so IDR allocation can coexist cleanly.
