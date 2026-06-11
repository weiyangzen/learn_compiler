# Research: sources/bpf-next/include/uapi/drm/rocket_accel.h

Source group: `group-003864-246286aad3f5`
Grouped report: `Docs/researches/groups/group-003864-246286aad3f5_research.md`

## `sources/bpf-next/include/uapi/drm/rocket_accel.h`
- Purpose: very small NPU/accelerator DRM UAPI for BO creation, CPU/NPU ownership transitions, and multi-job/task submission.
- Important symbols/configuration: only four ioctls are exposed: `CREATE_BO`, `SUBMIT`, `PREP_BO`, `FINI_BO`; `drm_rocket_job` separates task arrays from input/output BO handle arrays and versions them with `task_struct_size`/`job_struct_size`.
- Core ABI surface: `drm_rocket_create_bo` returns both GEM handle and device-visible `dma_address` plus mmap offset; `drm_rocket_prep_bo`/`fini_bo` model explicit CPU cache/synchronization ownership; `drm_rocket_submit` passes an array of `drm_rocket_job`, each with sequential tasks on one core.
- Dependencies/integration: includes `drm.h`; integrates GEM BOs with a private per-fd DMA address space and an NPU scheduler that infers dependencies from BO read/write sets.
- Risks/study notes: the ABI is simple but underspecified compared to mature GPU headers. Watch reserved-zero fields, the 32-bit `regcmd` DMA-address field in `drm_rocket_task`, and struct-size versioning for forward compatibility. The ownership transition ioctls are the most important semantic detail because they imply explicit cache coherency management by userspace.
