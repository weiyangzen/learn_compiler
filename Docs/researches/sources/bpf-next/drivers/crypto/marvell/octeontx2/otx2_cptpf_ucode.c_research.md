# Research: sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptpf_ucode.c

Source group: `group-001246-6d3d3aec5843`
Grouped report: `Docs/researches/groups/group-001246-6d3d3aec5843_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptpf_ucode.c`
Purpose: PF-side engine-group and microcode manager. It loads firmware files, parses microcode type/version, reserves engines, programs UCODE_BASE, attaches/detaches/enables/disables cores, discovers engine capabilities, and supports devlink custom engine-group operations.

Important symbols/configuration: firmware load constants (`LOADFVC_*`, `CTX_FLUSH_TIMER_CNT`), firmware inventory helpers (`load_fw`, `get_ucode`, `get_ucode_type`), group lifecycle (`create_engine_group`, `delete_engine_group`, `create_engine_grps`, `delete_engine_grps`), mirroring logic, capability discovery via `LOAD_FVC`, and devlink hooks `otx2_cpt_dl_custom_egrp_create/delete`.

Dependencies: firmware API, string helpers, common CPT/PF/LF/request-manager headers, RVU register macros, DMA-coherent memory for microcode images.

Integration role: this is the PF’s main hardware provisioning layer. Everything crypto-capable depends on it to turn available AE/SE/IE cores plus firmware blobs into usable engine groups and to advertise capabilities to VFs.

Risks: many state transitions span firmware data, DMA allocations, engine bitmaps, and AF register writes; mirroring logic mutates requested engine counts in place; some flows assume only one control actor due to `eng_grps->lock`; failure cleanup is complex and critical.

Study notes: focus on three flows separately: default group creation, capability-discovery temporary groups, and devlink custom group creation. Also track CN10K-specific post-group AF_CTL/CTX_FLUSH/errata programming at the end of `otx2_cpt_create_eng_grps()`.
