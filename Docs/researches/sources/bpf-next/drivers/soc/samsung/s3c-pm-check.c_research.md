# Research: sources/bpf-next/drivers/soc/samsung/s3c-pm-check.c

Source group: `group-003294-d20f7a4b1493`
Grouped report: `Docs/researches/groups/group-003294-d20f7a4b1493_research.md`

## `sources/bpf-next/drivers/soc/samsung/s3c-pm-check.c`
- Purpose/integration: Suspend/resume RAM integrity checker for Samsung S3C; walks `iomem_resource`, computes CRC32 per `CHECK_CHUNKSIZE`, stores them before suspend, and rechecks them after resume.
- Key details/risks: Core helpers are `s3c_pm_run_res()`, `s3c_pm_countram()`, `s3c_pm_makecheck()`, and `s3c_pm_runcheck()`; it skips the current stack page and the CRC buffer itself during restore verification. Risks are old-style assumptions: direct `phys_to_virt()` access to all RAM, GNU pointer arithmetic on `void *`, and 32-bit-centric stack-page math (`(u32)&calc`), so this is tightly tied to legacy ARM memory layout expectations.
