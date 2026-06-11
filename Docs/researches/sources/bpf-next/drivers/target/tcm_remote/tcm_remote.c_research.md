# Research: sources/bpf-next/drivers/target/tcm_remote/tcm_remote.c

Source group: `group-003360-44bf9d4a414e`
Grouped report: `Docs/researches/groups/group-003360-44bf9d4a414e_research.md`

## `sources/bpf-next/drivers/target/tcm_remote/tcm_remote.c`
- Purpose: implements a dummy TCM fabric used to model remote/peer target endpoints in configfs.
- Important symbols/config: `tcm_remote_make_wwn()` infers protocol from name prefixes (`naa.`, `fc.`, `0x`, `iqn.`); `tcm_remote_make_tpg()` allocates one of `TL_TPGS_PER_HBA` static TPG slots; `remote_ops` registers no-op command callbacks and simple port link/unlink hooks.
- Dependencies: target fabric core and configfs. No real transport/data-plane code is present.
- Integration role: exposes remote target WWNs/TPGs/LUN topology so TCM can represent clustered peers even though this fabric does not carry I/O.
- Risks: name parsing is prefix-based and permissive beyond length checks; TPG storage is a fixed array inside `tcm_remote_hba`, so state reuse depends on correct configfs lifecycle.
- Study notes: every command-related fabric op is a dummy returning success/void, which underscores that this module is metadata plumbing, not a transport backend.
