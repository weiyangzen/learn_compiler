# Research: sources/bpf-next/drivers/gpu/drm/scheduler/tests/sched_tests.h

Source group: `group-001804-d18194b1c3d1`
Grouped report: `Docs/researches/groups/group-001804-d18194b1c3d1_research.md`

## `sources/bpf-next/drivers/gpu/drm/scheduler/tests/sched_tests.h`
Purpose: shared mock-scheduler ABI for the tests and backend. It defines `drm_mock_scheduler`, `drm_mock_sched_entity`, `drm_mock_sched_job`, flag bits like `DRM_MOCK_SCHED_JOB_TIMEDOUT`, inline cast helpers, submit/wait helpers, and depends on KUnit, `dma_fence`, `hrtimer`, and core `gpu_scheduler`; integration-wise it is the contract all scheduler tests use. Risks/study notes: helper behavior assumes `s_fence` exists after job init and uses KUnit assertions inside inline wait paths, so misuse can abort tests rather than return ordinary failures.
