# Research: sources/bpf-next/include/linux/firmware/qcom/qcom_tzmem.h

Source group: `group-003757-5b5527aec2bd`
Grouped report: `Docs/researches/groups/group-003757-5b5527aec2bd_research.md`

## `sources/bpf-next/include/linux/firmware/qcom/qcom_tzmem.h`
- Purpose: allocator API for TrustZone-accessible memory pools, with optional shared-memory bridge creation.
- Important symbols/config:
  - Growth policies: `enum qcom_tzmem_policy` with `STATIC`, `MULTIPLIER`, `ON_DEMAND`.
  - Pool config: `struct qcom_tzmem_pool_config`.
  - API: pool create/free, devm variant, `qcom_tzmem_alloc/free`, `qcom_tzmem_to_phys`.
  - Cleanup helper: `DEFINE_FREE(qcom_tzmem, ...)`.
  - `CONFIG_QCOM_TZMEM_MODE_SHMBRIDGE` gates bridge functions; stubs are no-ops/success otherwise.
- Dependencies: device model, GFP flags, cleanup helpers.
- Integration role: provides the “must be TZ memory” backing required by SCM/QSEE operations.
- Risks: pool growth policy and max size matter for secure-memory pressure; bridge stubs succeeding when disabled may hide missing functionality if callers assume a real handle was created.
- Study notes: the API is intentionally generic; ownership/lifetime patterns are important because allocations are just `void *` with physical translation done separately.
