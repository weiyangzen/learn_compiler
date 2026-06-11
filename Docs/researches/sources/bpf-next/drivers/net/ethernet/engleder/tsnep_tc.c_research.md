# Research: sources/bpf-next/drivers/net/ethernet/engleder/tsnep_tc.c

Source group: `group-002448-69575bfadf47`
Grouped report: `Docs/researches/groups/group-002448-69575bfadf47_research.md`

## `sources/bpf-next/drivers/net/ethernet/engleder/tsnep_tc.c`
- Purpose: TSNEP traffic-control implementation, specifically TAPRIO offload and capability reporting for the hardware gate-control engine.
- Important symbols/config: `TSNEP_MAX_GCL_NUM` reserves one extra hardware slot for inserted transition operations. Core logic lives in `tsnep_validate_gcl()`, `tsnep_write_gcl()`, `tsnep_enable_gcl()`, `tsnep_extend_gcl()`, `tsnep_cut_gcl()`, and `tsnep_taprio()`.
- Dependencies: uses `struct tc_taprio_qopt_offload`, TSNEP GCL/register definitions, and `adapter->gate_control_lock`, `adapter->gcl[]`, `adapter->next_gcl`, `adapter->gate_control_active`.
- Integration role: `tsnep_tc_setup()` dispatches `TC_QUERY_CAPS` and `TC_SETUP_QDISC_TAPRIO`; init/cleanup set safe hardware defaults and disable active schedules when tearing down.
- Risks/study notes: transition logic is the interesting part. The driver computes a “change limit”, then either inserts an extra operation or cuts/extends the old cycle so the new list starts on a valid future boundary. Timeout/retry handling is built around `TSNEP_GC_ENABLE_TIMEOUT` to reject late enables. This file is the scheduling/control-plane half of the TSNEP TSN feature set.
