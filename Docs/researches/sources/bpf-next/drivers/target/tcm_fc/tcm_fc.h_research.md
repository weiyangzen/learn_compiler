# Research: sources/bpf-next/drivers/target/tcm_fc/tcm_fc.h

Source group: `group-003360-44bf9d4a414e`
Grouped report: `Docs/researches/groups/group-003360-44bf9d4a414e_research.md`

## `sources/bpf-next/drivers/target/tcm_fc/tcm_fc.h`
- Purpose: shared declarations for the FC target fabric implementation.
- Important symbols/config: key structs are `ft_sess`, `ft_tport`, `ft_tpg`, `ft_lport_wwn`, and `ft_cmd`; `FT_SESS_HASH_BITS/SIZE` define the session hash; `TCM_FC_DEFAULT_TAGS` sizes per-session command preallocation.
- Dependencies: depends on libfc types (`fc_lport`, `fc_seq`, `fc_frame`) and target core types (`se_session`, `se_cmd`, `se_portal_group`).
- Integration role: defines the bridge objects between FC transport entities and target core concepts.
- Risks: `ft_cmd` embeds `se_cmd` and transport-specific state; lifetime errors here would affect protocol correctness. Session hashing is by `port_id`, so FC_ID churn or stale teardown must be handled carefully by implementation files.
- Study notes: `ft_cmd` is the central command envelope for the data path; `ft_tport` is the per-local-port hub that owns the RCU-protected session hash.
