# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_int_process_v9.c

Source group: `group-001371-2afa3426d688`
Grouped report: `Docs/researches/groups/group-001371-2afa3426d688_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_int_process_v9.c`
- Purpose: GFX9 interrupt processing, including legacy PASID patch-up for no-HWS scheduling and multi-XCC variants for 9.4.3/9.4.4/9.5.0.
- Important symbols: `KFD_CONTEXT_ID_GET_SQ_INT_DATA`, `context_id_expected`, `event_interrupt_poison_consumption_v9`, `event_interrupt_isr_v9_4_3`, `event_interrupt_class_v9[_4_3]`.
- Dependencies: pulls in SMI and RAS support, scheduler policy from DQM, firmware/IP version checks, and node routing helpers.
- Integration role: bridges raw IH entries into KFD event/debug/fault/poison actions while compensating for older firmware quirks such as missing PASID and bogus zero `context_id`.
- Risks: heavy generation/firmware branching increases maintenance risk; PASID patching mutates copied IH entries based on `vmid_pasid`, so scheduler state must stay exact; VM-fault `NoExecute` has the same unset-`prot_exec` issue.
- Study notes: GFX9 SQ payload is reconstructed across `context_id0/1`, unlike later flat layouts; poison handling is broader here and picks reset mode based on IP version and PMFW version.
