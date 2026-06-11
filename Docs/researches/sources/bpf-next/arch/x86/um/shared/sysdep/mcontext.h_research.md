# Research: sources/bpf-next/arch/x86/um/shared/sysdep/mcontext.h

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/shared/sysdep/mcontext.h`
Purpose: shared declarations and macro to extract `faultinfo` from host `mcontext_t`. Important symbols: `GET_FAULTINFO_FROM_MC`, state conversion function declarations. Integration role: header contract between stubs, signal code, and `os-Linux/mcontext.c`. Risks/study notes: 32-bit uses direct `cr2`; 64-bit reads it from `gregs[REG_CR2]`.
