# Research: sources/bpf-next/drivers/gpu/drm/scheduler/tests/mock_scheduler.c

Source group: `group-001804-d18194b1c3d1`
Grouped report: `Docs/researches/groups/group-001804-d18194b1c3d1_research.md`

## `sources/bpf-next/drivers/gpu/drm/scheduler/tests/mock_scheduler.c`
Purpose: test-only mock GPU backend for DRM scheduler KUnit coverage. Key symbols are `drm_mock_sched_{new,fini,advance}`, entity/job allocators, and backend ops `run_job/timedout_job/free_job/cancel_job`, built on `drm_sched`, `dma_fence`, `hrtimer`, and a locked `job_list`; integration role is to let tests drive completion either by timer or manual timeline advancement. Risks/study notes: timeout/cancel paths own both fence signaling and job cleanup, so fence refcounts, `list_del()`, and lock ordering are the critical invariants.
