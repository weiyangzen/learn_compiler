# Research: sources/bpf-next/drivers/target/tcm_remote/tcm_remote.h

Source group: `group-003360-44bf9d4a414e`
Grouped report: `Docs/researches/groups/group-003360-44bf9d4a414e_research.md`

## `sources/bpf-next/drivers/target/tcm_remote/tcm_remote.h`
- Purpose: declares the minimal data structures for the remote target fabric.
- Important symbols/config: `TCM_REMOTE_VERSION`, `TL_WWN_ADDR_LEN`, `TL_TPGS_PER_HBA`; `struct tcm_remote_hba` owns protocol ID, remote address string, fixed TPG array, and `se_wwn`.
- Dependencies: basic kernel and device types; paired with `tcm_remote.c`.
- Integration role: stores configfs-backed emulated remote target identity.
- Risks: fixed-size address/TPG limits are ABI-like constraints for this module.
- Study notes: the static `remote_hba_tpgs[]` explains why TPG creation is index-based rather than dynamically allocated.
