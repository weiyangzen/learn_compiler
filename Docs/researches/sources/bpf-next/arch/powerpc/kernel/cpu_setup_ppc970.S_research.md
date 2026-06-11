# Research: sources/bpf-next/arch/powerpc/kernel/cpu_setup_ppc970.S

Source group: `group-000818-68641e91671a`
Grouped report: `Docs/researches/groups/group-000818-68641e91671a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/cpu_setup_ppc970.S`
- Purpose: setup/preinit/restore routines for PPC970-family 64-bit CPUs.
- Important symbols: `__cpu_preinit_ppc970`, `__setup_cpu_ppc970`, `__setup_cpu_ppc970MP`, `__restore_cpu_ppc970`, shared `cpu_state_storage`.
- Dependencies: HV-mode check, HID0/1/4/5 and HIOR manipulation, `CPU_SPEC_FEATURES` offset for stripping `CPU_FTR_HVMODE` when Apple-style non-HV mode is detected.
- Integration role: preinit normalizes HID state before MMU-off transitions; setup enables nap/power-management bits, attempts LPES configuration, and snapshots CPU state for later restore.
- Risks/study notes: setup probes whether LPES1 “sticks” to infer real HV capability; restore assumes saved state in a single global buffer and manually clears `rm_ci` before memory access.
