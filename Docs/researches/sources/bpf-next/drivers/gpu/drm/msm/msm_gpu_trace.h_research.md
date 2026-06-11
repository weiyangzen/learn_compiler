# Research: sources/bpf-next/drivers/gpu/drm/msm/msm_gpu_trace.h

Source group: `group-001721-b580c0d6f210`
Grouped report: `Docs/researches/groups/group-001721-b580c0d6f210_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/msm_gpu_trace.h`
- Purpose: defines ftrace tracepoints for MSM GPU submission, retirement, frequency changes, shrinker activity, suspend/resume, preemption, MMU prealloc cleanup, and register access.
- Key events: `msm_gpu_submit`, `msm_gpu_submit_flush`, `msm_gpu_submit_retired`, `msm_gpu_freq_change`, `msm_gem_shrink`, `msm_gem_purge_vmaps`, `msm_mmu_prealloc_cleanup`, and `msm_gpu_regaccess`.
- Integration role: these tracepoints are consumed throughout submit, shrinker, devfreq, MMU, and power-management paths for runtime observability without altering control flow.
- ABI/build relevance: standard Linux `TRACE_EVENT` header pattern with `TRACE_INCLUDE_PATH ../../drivers/gpu/drm/msm` and a separate C file to instantiate tracepoints.
- Study notes: `msm_gpu_freq_change` deliberately reports MHz rather than raw Hz; shrinker tracing breaks reclaim into purge/evict/active variants.
