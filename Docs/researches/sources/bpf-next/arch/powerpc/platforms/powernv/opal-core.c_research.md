# Research: sources/bpf-next/arch/powerpc/platforms/powernv/opal-core.c

Source group: `group-000846-0371127538d5`
Grouped report: `Docs/researches/groups/group-000846-0371127538d5_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-core.c`
- Purpose: Exports OPAL MPIPL-preserved firmware memory and CPU state as an ELF core file under sysfs.
- Important symbols/config: `opalcore_config`, `opalcore_append_cpu_notes()`, `create_opalcore()`, `read_opalcore()`, `release_core_store()`, and init via `fs_initcall(opalcore_init)`; binary sysfs file is `core` under `opal/mpipl` with compatibility symlink.
- Dependencies/integration: consumes OPAL MPIPL metadata tags (`OPAL_MPIPL_TAG_OPAL`, `TAG_CPU`), OF properties from `ibm,opal`, fadump CPU-state helpers from `opal-fadump.h`, and ELF note/program-header construction.
- Risks/study notes: relies on preserved physical memory still being directly addressable via `__va`; version mismatches are warned but tolerated. The layout builder is central: one PT_NOTE plus multiple PT_LOAD segments assembled from firmware metadata.
