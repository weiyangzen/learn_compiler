# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_cik.c

Source group: `group-001371-2afa3426d688`
Grouped report: `Docs/researches/groups/group-001371-2afa3426d688_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_cik.c`
- Purpose: CIK-era MQD manager implementation for CP/HIQ/DIQ/SDMA queues.
- Important symbols: `mqd_manager_init_cik`, `init_mqd[_hiq|_sdma]`, `update_mqd[_hiq|_sdma]`, `load_mqd`, `restore_mqd`, `checkpoint_mqd`.
- Dependencies: CIK register/structure headers and generic MQD helper functions.
- Integration role: fills the `mqd_manager` vtable for older hardware generations, including queue state encoding into `struct cik_mqd` and SDMA register shadows.
- Risks: many fields are programmed with magic constants and bit shifts; CIK-specific assumptions like 4-SE arrays and no EOP memory on Mullins-era chips are embedded directly.
- Study notes: HIQ uses the same MQD format as user queues but toggles `PRIV_STATE`/`KMD_QUEUE`; AQL queues enable `cp_hqd_iq_rptr = AQL_ENABLE`.
