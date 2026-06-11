# Research: sources/bpf-next/arch/powerpc/platforms/pseries/papr_scm.c

Source group: `group-000851-ee88c56dfae8`
Grouped report: `Docs/researches/groups/group-000851-ee88c56dfae8_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/papr_scm.c`
- Purpose: large PAPR Storage Class Memory driver that binds hypervisor SCM regions, exposes them as NVDIMMs/regions, supports metadata ioctls, PAPR PDSMs, health/perf sysfs, poison handling, and optional perf PMU integration.
- Key symbols/config: `struct papr_scm_priv` holds DRC identity, bind state, NVDIMM bus/region objects, health cache, dirty-shutdown counter, perf-stat sizing, and injection mask; binding flows through `drc_pmem_bind()/unbind()/query_n_bind()`, metadata via `H_SCM_{READ,WRITE}_METADATA`, health via `H_SCM_HEALTH`, perf via `H_SCM_PERFORMANCE_STATS`, and ioctl/PDSM dispatch through `papr_scm_ndctl()` plus `papr_scm_service_pdsm()`.
- Dependencies/integration/risk: tightly coupled to `libnvdimm`, OF properties (`ibm,my-drc-index`, block geometry, GUID, flags), machine-check notifier flow, and Power hypervisor hcalls. Visible risks/study notes: arithmetic on `blocks * block_size` is called out once as a potential overflow, `pdsm_cmd_desc()` uses `if (cmd >= 0 || cmd < ARRAY_SIZE(...))` which makes the bounds check effectively always true for nonnegative enums, metadata read/write use direct typed stores from byte buffers, and many operations rely on retry/long-busy loops with hypervisor-specific semantics.
