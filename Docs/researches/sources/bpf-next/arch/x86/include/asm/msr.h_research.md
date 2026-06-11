# Research: sources/bpf-next/arch/x86/include/asm/msr.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/msr.h`
- Purpose: main x86 MSR access API and helpers, including raw/native access, safe access, tracing, and SMP cross-CPU operations.
- Key symbols/config: `__rdmsr`, `__wrmsrq`, `native_*`, traced `native_read_msr` / `native_write_msr`, safe variants, `rdmsr`/`wrmsr` wrappers, `wrmsrns`, `msrs_alloc/free`, `msr_set_bit/clear_bit`, `rdmsr*_on_cpu`, per-CPU `struct msr`.
- Dependencies/integration: depends on `msr-index.h`, x86 exception-table annotations, optional paravirt, tracepoints, and SMP helpers.
- Risks: raw primitives are intentionally minimal; comments explicitly forbid piggybacking functionality. Safe variants rely on extable exception fixups. Tracing is conditional and must not perturb raw access semantics.
- Study notes: understand the layering: raw `__rdmsr/__wrmsrq` -> native traced helpers -> paravirt/generic wrappers -> SMP helpers.
