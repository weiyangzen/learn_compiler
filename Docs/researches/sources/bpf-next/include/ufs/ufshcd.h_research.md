# Research: sources/bpf-next/include/ufs/ufshcd.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/ufs/ufshcd.h`
Purpose: main internal host-controller driver interface for UFS, defining `ufs_hba`, request bookkeeping, power/link state, variant ops, scaling/gating data, stats, and many helper APIs. This is the central integration header across SCSI, PM, devfreq, crypto, MCQ, and UniPro; risk is extreme coupling, config-dependent layout, and many callback contracts that platform code must implement correctly.
