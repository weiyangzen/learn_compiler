# Research: sources/bpf-next/arch/x86/hyperv/Makefile

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/hyperv/Makefile`
- Purpose: build rules for x86 Hyper-V support objects.
- Important symbols/config: base objects `hv_init.o mmu.o nested.o irqdomain.o ivm.o`; conditional `hv_apic.o` on 64-bit; VTL objects under `CONFIG_HYPERV_VTL_MODE`; crash/trampoline objects under `CONFIG_MSHV_ROOT` and `CONFIG_CRASH_DUMP`; generated header rule for `mshv-asm-offsets.h`.
- Dependencies/integration: ties assembly offset generation into build; removes `-pg` and stack protector for `hv_trampoline.o`.
- Risks/study notes: trampoline/crash objects have specific build flags because they run in constrained crash/devirtualization contexts.
