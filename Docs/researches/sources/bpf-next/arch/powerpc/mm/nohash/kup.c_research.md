# Research: sources/bpf-next/arch/powerpc/mm/nohash/kup.c

Source group: `group-000837-0ea76ff4b244`
Grouped report: `Docs/researches/groups/group-000837-0ea76ff4b244_research.md`

## `sources/bpf-next/arch/powerpc/mm/nohash/kup.c`
Very small KUAP setup hook for nohash platforms. `setup_kuap()` either disables `MMU_FTR_KUAP` on the boot CPU when requested or enables protection by calling `prevent_user_access(KUAP_READ_WRITE)` and logging activation.

Dependencies are `cur_cpu_spec`, `boot_cpuid`, and asm KUAP helpers. Integration role is one-time early policy initialization under `CONFIG_PPC_KUAP`; the code intentionally mutates CPU feature bits only on the boot CPU when disabled, which is a study point if later code assumes per-system rather than per-CPU state.
