# Research: sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/ivsrcid_vislands30.h

Source group: `group-001573-5025941a3a36`
Grouped report: `Docs/researches/groups/group-001573-5025941a3a36_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/ivsrcid_vislands30.h`
- Purpose: older Volcanic Islands (VI) interrupt source and extended-ID map spanning display, GPU, SDMA, thermal, MMU/protection, VCE/UVD, and virtualization/mailbox events.
- Important symbols/configuration: paired `VISLANDS30_IV_SRCID_*` and `VISLANDS30_IV_EXTID_*` macros for display v-update/page-flip/vertical interrupts/HPD, plus standalone source IDs for SRBM/GRBM faults, VM faults, ACP, VCE, CP, SDMA, thermal triggers, and synthetic VM-context aggregations (`VISLANDS30_IV_SRCID_VM_CONTEXT_ALL`).
- Dependencies/integration: this is a broader pre-DCN/pre-modernized map used by VI-era interrupt decode logic. Extended IDs are essential because many display interrupts share a single source ID.
- Risks: naming is inconsistent across eras (`CP_INT_RB` vs later `CP_RB_INTERRUPT_PKT`; `CP_GUI_IDLE/BUSY` vs later `CTX_EMPTY/BUSY`). Some IDs are duplicated with ASIC-specific aliases like `CARRIZO_IV_SRCID_CP_COMPUTE_QUERY_STATUS`. The synthetic VM-context IDs are explicitly not hardware IDs.
- Study notes: unlike the later per-IP-version headers, this file is multi-domain and mixes true source IDs with extended-ID decoding conventions. Treat it as a legacy umbrella map, not a single-engine table.
