# Research: sources/bcc/tools/kvmexit.py

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/kvmexit.py`
- Purpose: counts KVM VM-exit reasons per VM/thread and prints aggregated exit-reason statistics, with vendor-specific decoding for Intel VMX and AMD SVM.
- Important symbols/config: BPF side uses a per-CPU hash `pcpu_kvm_stat` plus per-CPU cache `pcpu_cache` keyed by `pid_tgid`; userspace selects exit-reason tables from `KVM_EXIT_REASONS_BY_VENDOR` after checking `/proc/cpuinfo` and `/dev/kvm`.
- Dependencies/integration: relies on `kvm:kvm_exit` tracepoint; userspace postprocessing parallelizes per-CPU summation with `multiprocessing.Pool`; CLI supports PID/TID/vCPU/all-thread selection.
- Risks/study notes: event counts live partly in per-CPU cache and partly in the map, so postprocessing must consult both; filtering and display logic are more complex than the BPF side, especially for PID-collapse vs per-TID views.
