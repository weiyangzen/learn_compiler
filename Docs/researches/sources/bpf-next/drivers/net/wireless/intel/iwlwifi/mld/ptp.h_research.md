# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/ptp.h

Source group: `group-002812-1184ddbc707f`
Grouped report: `Docs/researches/groups/group-002812-1184ddbc707f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/ptp.h`
- Purpose: defines `struct ptp_data` state and exports PTP lifecycle/time-adjustment helpers.
- Important fields: adjustment lock, `delta`, scale anchor (`scale_update_gp2`, `scale_update_adj_time_ns`), `scaled_freq`, wrap tracking (`last_gp2`, `wrap_counter`), and hourly delayed work.
- Integration role: embedded in `struct iwl_mld`; used both by the PTP clock implementation and monitor-mode RX timestamp conversion in `rx.c`.
- Study notes: comment documents the wrap-tracking worker as “detect workarounds”; context shows this means wraparounds.
