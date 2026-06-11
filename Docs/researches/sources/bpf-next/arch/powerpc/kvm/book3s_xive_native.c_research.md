# Research: sources/bpf-next/arch/powerpc/kvm/book3s_xive_native.c

Source group: `group-000831-b5a6abc8434c`
Grouped report: `Docs/researches/groups/group-000831-b5a6abc8434c_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_xive_native.c`
- Purpose: implements the KVM XIVE native device, where the guest programs XIVE concepts directly rather than using XICS compatibility abstractions.
- Important symbols: `kvmppc_xive_native_set_source()` creates native sources; `kvmppc_xive_native_set_source_config()` applies server/priority/mask/EISN config; `kvmppc_xive_native_set_queue_config()` binds guest EQ pages into host XIVE queues; `kvmppc_xive_native_mmap()` exposes TIMA and ESB pages.
- Device/control role: `kvm_xive_native_ops` supports `RESET`, `EQ_SYNC`, `NR_SERVERS`, source config groups, queue config groups, and `mmap`; `kvmppc_xive_native_get_vp()/set_vp()` serialize per-vCPU VP state for migration.
- Dependencies: shares most core data structures from `book3s_xive.h`, calls OPAL/XIVE native queue and IRQ configuration APIs, and uses Linux VM fault handlers to map device pages into the guest.
- Integration role: this is the native-mode sibling to `book3s_xive.c`; it reuses common cleanup, target selection, and source-block management helpers while adding native ioctl groups and memory mapping behavior.
- Risks: queue restore pins guest memory pages and assumes valid page size/alignment; ESB/TIMA fault handlers trust source validity and page offsets; reset/sync semantics rely on source masking before queue synchronization.
- Study notes: compared with `book3s_xive.c`, this file is less about emulating XICS semantics and more about exposing controlled slices of real XIVE state to userspace and the guest.
