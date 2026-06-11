# Research: sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_perfmon.c

Source group: `group-001638-740f42d571b3`
Grouped report: `Docs/researches/groups/group-001638-740f42d571b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_perfmon.c`
Purpose: defines performance-monitor domains/signals and the logic to enumerate, validate, and sample them. Sampling is register-driven and sometimes pipe-aggregated across multiple pixel pipes.
Important symbols/config: `struct etnaviv_pm_signal`, `struct etnaviv_pm_domain`, `struct etnaviv_pm_domain_meta`, helper readers `perf_reg_read`, `pipe_perf_reg_read`, `pipe_reg_read`, special cases `hi_total_cycle_read`/`hi_total_idle_cycle_read`, domain tables `doms_3d`, `doms_2d`, `doms_vg`, and APIs `etnaviv_pm_query_dom`, `etnaviv_pm_query_sig`, `etnaviv_pm_req_validate`, `etnaviv_perfmon_process`. Domains are exposed conditionally by `gpu->identity.features`.
Integration role: submit validation copies userspace PM requests into kernel `pmrs`, and GPU sync points call `etnaviv_perfmon_process()` before/after command execution. Risks/study notes: `etnaviv_perfmon_process()` writes `*(bo + pmr->offset)` even though validation treated `offset` as a byte offset, so this visible code suggests a unit mismatch hazard unless callers preconvert elsewhere; pipe-select routines require `gpu->lock` and must restore pipe 0 to avoid hangs.
