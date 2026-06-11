# Research: sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace-decl.h

Source group: `group-000823-18e1fed1feaa`
Grouped report: `Docs/researches/groups/group-000823-18e1fed1feaa_research.md`

## `sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace-decl.h`
Purpose: shared declarations, enum indices, and feature-dependent constants for the ptrace/regset implementation set.

Important symbols/configuration: `MSR_DEBUGCHANGE` defines which MSR bits userspace may alter, switching to zero when advanced debug regs are present; `PT_MAX_PUT_REG` differs on PPC32 vs PPC64; `enum powerpc_regset` indexes the regset tables; prototypes declare whichever backend object files the Makefile selects.

Dependencies/integration: included across all ptrace source files; its enum ordering must match regset arrays in `ptrace-view.c`.

Risks: declaration/config skew can create ODR-style build failures or mismatched regset indexing.

Study notes: treat this as the ABI/control-plane header for the ptrace subtree.
