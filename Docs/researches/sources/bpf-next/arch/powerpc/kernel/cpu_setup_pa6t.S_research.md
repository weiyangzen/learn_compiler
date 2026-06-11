# Research: sources/bpf-next/arch/powerpc/kernel/cpu_setup_pa6t.S

Source group: `group-000818-68641e91671a`
Grouped report: `Docs/researches/groups/group-000818-68641e91671a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/cpu_setup_pa6t.S`
- Purpose: PA Semi PA6T CPU setup/restore shim.
- Important symbols: `__setup_cpu_pa6t`, `__restore_cpu_pa6t`.
- Dependencies: HV-mode detection via `MSR_HV`, SPRs `HID5` and `LPCR`.
- Integration role: if running in hypervisor mode, it enables a small fixed set of HID5/LPCR bits; restore is identical to setup.
- Risks/study notes: extremely minimal and opaque because register bit meanings are embedded as literals (`0x38`, `0x7000`); non-HV mode does nothing and leaves the CPU spec’s HVMODE assumptions to higher layers.
