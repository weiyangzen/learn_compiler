# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_int_process_v11.c

Source group: `group-001371-2afa3426d688`
Grouped report: `Docs/researches/groups/group-001371-2afa3426d688_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_int_process_v11.c`
- Purpose: GFX11 interrupt processing with added poison-consumption/RAS handling and slightly different SQ packet layouts. Exports `event_interrupt_class_v11`.
- Important symbols: `print_sq_intr_info_*`, `event_interrupt_poison_consumption_v11`, `KFD_CTXID0_*` extractors, `SOC21_*` client/source IDs.
- Dependencies: adds `kfd_smi_events.h`, VMC fault source definitions, and RAS/reset hooks such as `amdgpu_amdkfd_ras_poison_consumption_handler`.
- Integration role: combines debugger event generation, SMI VM-fault notifications, queue reset attempts on poison consumption, and normal event signaling from the common KFD interrupt workqueue.
- Risks: `print_sq_intr_info_error` extracts `SIMD_ID`/`WGP_ID` from `context_id0` using `...CTXID1` fields, which looks like a logging-only decode bug; VM-fault exception data again never derives `prot_exec`, so execute faults are not surfaced through `NoExecute`.
- Study notes: ISR rejects MES fence `CP_END_OF_PIPE` packets via `AMDGPU_FENCE_MES_QUEUE_FLAG`; SQ error interrupts now trigger poison flow for non-illegal-inst/non-memviolation error types.
