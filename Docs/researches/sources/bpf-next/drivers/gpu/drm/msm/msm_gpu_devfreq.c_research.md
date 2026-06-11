# Research: sources/bpf-next/drivers/gpu/drm/msm/msm_gpu_devfreq.c

Source group: `group-001721-b580c0d6f210`
Grouped report: `Docs/researches/groups/group-001721-b580c0d6f210_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/msm_gpu_devfreq.c`
- Purpose: GPU devfreq integration for frequency scaling, boost, and idle clamping.
- Important symbols: `msm_devfreq_target()` applies governor-selected OPPs, but if the GPU is idle it only updates `df->idle_freq`; `msm_devfreq_get_dev_status()` reports total/busy time from `gpu_busy()` sampling; `msm_devfreq_profile` uses `simple_ondemand` with 50 ms polling.
- Idle/active handling: `msm_devfreq_idle()` schedules `idle_work`, which optionally clamps hardware to minimum while preserving a shadow `idle_freq`; `msm_devfreq_active()` cancels that transition, restores the saved target frequency, and may temporarily boost if the GPU was idle long enough to confuse governor utilization.
- Boosting: `msm_devfreq_boost()` raises a PM QoS min-frequency request for one polling interval; note the explicit Hz-to-kHz conversion for PM QoS.
- Initialization: sets governor thresholds in `priv->gpu_devfreq_config`, registers the devfreq device, optional cooling device, and two hrtimer-backed worker jobs.
- Dependencies/integration: driven by `msm_gpu_submit()`/retire active-idle transitions and PM resume/suspend hooks; relies on backend `gpu_busy`, optional `gpu_get_freq`/`gpu_set_freq`, and OPP tables.
- Risks/study notes: dual locking exists (`df->lock` plus `df->devfreq->lock`); shadow-frequency behavior is subtle and easy to misunderstand when reading stats or debugging governor decisions.
