# Research: sources/bpf-next/drivers/net/ethernet/intel/igc/igc_tsn.c

Source group: `group-002518-4dada6fe5775`
Grouped report: `Docs/researches/groups/group-002518-4dada6fe5775_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_tsn.c`
- Purpose: TSN offload control for `igc`, covering frame preemption (FPE), launch time/taprio/Qbv, CBS/Qav, queue arbitration, and related buffer/register programming.
- Important symbols: `igc_fpe_init`, `igc_fpe_send_mpacket`, `igc_fpe_save_preempt_queue`, `igc_tsn_adjust_txtime_offset`, `igc_tsn_enable_offload`, `igc_tsn_disable_offload`, `igc_tsn_reset`, `igc_tsn_offload_apply`.
- Configuration/register use: programs `IGC_TQAVCTRL`, `IGC_TXQCTL`, `IGC_TXDCTL`, `IGC_STQT/ENDQT`, `IGC_QBVCYCLET*`, `IGC_BASET_*`, `IGC_GTXOFFSET`, `IGC_TXPBS`, `IGC_RXPBS`, `IGC_DTXMXPKTSZ`, and i226 retry-buffer control. FPE min fragment sizing is encoded through `IGC_TQAVCTRL_MIN_FRAG_MASK`.
- Dependencies: depends on adapter/ring state from `igc.h`, ETHTOOL MMSV APIs, TX descriptor helpers, PHC time registers (`IGC_SYSTIM*`), and queue metadata such as `launchtime_enable`, `cbs_enable`, `preemptible`.
- Integration role: converts user-configured TSN policies into hardware queue state; `igc_tsn_offload_apply` either applies directly or schedules a reset when TX mode must switch between legacy and TSN.
- Risks: heavy dependence on correct queue state and link speed; several features interact nontrivially (taprio, launch time, CBS, FPE); comments document silicon errata/workarounds, especially for i226 and future base time handling.
- Study notes: start with `igc_tsn_new_flags` and `igc_tsn_reset`, then inspect `igc_tsn_enable_offload` for the full programming sequence and per-queue policy mapping.
