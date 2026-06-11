# Research: sources/bpf-next/arch/powerpc/include/asm/perf_event.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/perf_event.h`
- Purpose: umbrella perf-event header selecting server or Freescale embedded PMU support and defining arch perf helpers.
- Important symbols/config: compile-time inclusion of `perf_event_server.h` and/or `perf_event_fsl_emb.h`, fallback stubs when PMU support is absent, `perf_arch_fetch_caller_regs`, and extended-reg access declarations.
- Dependencies/integration: interfaces perf core with PowerPC pt_regs/MSR conventions and optional PMU backends.
- Risks/study notes: `regs->result` is repurposed as a selector between MSR/SIAR in sampling paths; that convention matters for any consumer of the captured pt_regs.
