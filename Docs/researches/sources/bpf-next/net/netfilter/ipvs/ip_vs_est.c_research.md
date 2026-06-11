# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_est.c

Source group: `group-004105-ee92248d646c`
Grouped report: `Docs/researches/groups/group-004105-ee92248d646c_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_est.c`
Purpose: Per-netns estimator subsystem for IPVS statistics. It converts per-CPU packet/byte/connection counters into smoothed rates using dedicated kthreads.

Important symbols/configuration:
- `ip_vs_chain_estimation()` sums per-CPU counters and updates EWMA-like fields in `struct ip_vs_estimator`.
- `ip_vs_estimation_kthread()` runs periodic estimation on assigned chains/ticks.
- `ip_vs_start_estimator()` and `ip_vs_stop_estimator()` attach/detach `ip_vs_stats` objects from the estimator machinery.
- `ip_vs_est_reload_start()`, `ip_vs_est_kthread_start()`, `ip_vs_est_kthread_stop()`, and `est_reload_work_handler()` handle kthread config reloads.
- `ip_vs_est_calc_phase()` benchmarks and computes `est_chain_max`, then redistributes estimators across kthreads/chains.
- `ip_vs_zero_estimator()` and `ip_vs_read_estimator()` reset/decode rate values.

Dependencies and integration:
- Consumes per-CPU counters written in softirq paths by core/service/dest logic.
- Controlled through `netns_ipvs` fields and sysctls set in control code (`run_estimation`, cpulist, nice, thread limits).
- Total, service, and destination stats all use this same machinery.

Risks:
- Coordination spans `service_mutex`, `est_mutex`, RCU, delayed work, and kthread stop/start events.
- Estimators can temporarily live in `est_temp_list` before full placement, so startup/reload timing affects when rates become meaningful.
- The calculation phase intentionally tears down and redistributes estimator chains; reasoning about lifetime requires care.

Study notes:
- Start with the header comments; they explain the architecture better than the code alone.
- The key mental model is: producers update per-CPU counters cheaply, estimator threads periodically fold them into aggregate/rate snapshots.
- `ip_vs_est_calc_phase()` is the unusual part; it autotunes work-per-chain rather than using a fixed constant.
