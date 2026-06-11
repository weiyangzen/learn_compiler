# Research: sources/bpf-next/arch/x86/include/asm/kvm_page_track.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/kvm_page_track.h`
- Purpose: optional external write-tracking notifier API for KVM guest pages/memslots.
- Key symbols/config: under `CONFIG_KVM_EXTERNAL_WRITE_TRACKING`, defines `struct kvm_page_track_notifier_head`, `struct kvm_page_track_notifier_node`, callbacks `track_write` and `track_remove_region`, plus registration and GFN add/remove APIs.
- Dependencies/integration: integrated through KVM MMU/write-emulation paths; synchronization is explicitly split between `kvm->mmu_lock` for list mutation and `track_srcu` for read-side notification.
- Risks: callback users must tolerate notification after emulation, not raw trap time; lock ordering and SRCU lifetime are the main correctness constraints.
- Study notes: without the config, the header intentionally leaves an empty `kvm_page_track_notifier_node` so embedding code still compiles.
