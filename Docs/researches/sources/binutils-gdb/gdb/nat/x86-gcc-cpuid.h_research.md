# Research: sources/binutils-gdb/gdb/nat/x86-gcc-cpuid.h

Source group: `group-000334-ff4997df12fa`
Grouped report: `Docs/researches/groups/group-000334-ff4997df12fa_research.md`

## `sources/binutils-gdb/gdb/nat/x86-gcc-cpuid.h`
Purpose: vendored GCC `cpuid.h`-style implementation plus x86 feature-bit macros. Important content: vendor signatures, `bit_*` feature flags for multiple CPUID leaves/subleaves, inline asm macros `__cpuid`/`__cpuid_count`, and helpers `__get_cpuid_max`, `__get_cpuid`, `__get_cpuid_count`, `__cpuidex`. Integration: `x86-cpuid.h` wraps this file rather than exposing it directly to GDB code. Risks/study notes: low-level inline asm is architecture/compiler-sensitive; 32-bit builds include EFLAGS probing for CPUID availability and special handling for old CPUs that leave `%ebx/%ecx` undefined.
