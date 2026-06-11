# Research: sources/bpf-next/arch/powerpc/platforms/pseries/dtl.c

Source group: `group-000849-c2efef339f51`
Grouped report: `Docs/researches/groups/group-000849-c2efef339f51_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/dtl.c`
- Purpose: dispatch trace log support for SPLPAR, with two roles: optional debugfs exposure of per-CPU DTL buffers and stolen-time accounting for virtual CPU accounting.
- Important symbols/config: under `CONFIG_DTL`, `struct dtl` manages per-CPU buffers/read positions; `dtl_enable()`/`dtl_disable()` arbitrate exclusive readers. Under `CONFIG_VIRT_CPU_ACCOUNTING_NATIVE`, a secondary per-CPU ring/consumer path mirrors entries for debugfs while accounting code owns the underlying hardware log.
- Dependencies/integration: touches `lppaca` DTL fields, hypervisor DTL registration, debugfs, and local PACA accounting. `pseries_accumulate_stolen_time()` and `pseries_calculate_stolen_time()` are the runtime consumers outside debugfs.
- Risks/study notes: ring-buffer overflow is explicitly handled by skipping ahead when firmware index outruns the software reader. File reads require byte counts aligned to `sizeof(struct dtl_entry)`. Access is serialized by `dtl_access_lock` from the broader DTL subsystem, not defined here.
