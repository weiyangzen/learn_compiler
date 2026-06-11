# Research: sources/bpf-next/drivers/scsi/snic/snic_disc.h

Source group: `group-003279-e447ae7003c9`
Grouped report: `Docs/researches/groups/group-003279-e447ae7003c9_research.md`

## `sources/bpf-next/drivers/scsi/snic/snic_disc.h`
- Purpose: declarations and state structures for discovery and SNIC target objects.
- Important symbols/deps: `struct snic_disc`, `struct snic_tgt`, `enum snic_disc_state`, `enum snic_tgt_state`, and conversion helpers like `starget_to_tgt()` and `snic_tgt_chkready()`.
- Risks/study notes: `struct snic_tgt_priv` contains `char *name[SNIC_TGT_NAM_LEN]`, which is an array of pointers rather than a char buffer and looks suspicious; `disc_timeout` and callback fields are declared but not exercised in the visible subset.
