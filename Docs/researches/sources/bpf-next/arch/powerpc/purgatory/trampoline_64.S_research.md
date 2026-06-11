# Research: sources/bpf-next/arch/powerpc/purgatory/trampoline_64.S

Source group: `group-000852-435eea665e64`
Grouped report: `Docs/researches/groups/group-000852-435eea665e64_research.md`

## `sources/bpf-next/arch/powerpc/purgatory/trampoline_64.S`
Implements the 64-bit kexec trampoline/purgatory entry path, including fixed ABI offsets, optional backup copy, DT/OPAL/kernel pointer loading, run-at-load patching, and endian-correct final jump. The symbols `purgatory_start`, `run_at_load`, `kernel`, `dt_offset`, `opal_base`, `opal_entry`, and SHA placeholders are patch targets; risks are ABI fragility from `.org` offsets and the usual low-level MSR/endian handoff hazards.
