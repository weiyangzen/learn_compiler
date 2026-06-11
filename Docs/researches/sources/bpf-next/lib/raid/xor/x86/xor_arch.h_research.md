# Research: sources/bpf-next/lib/raid/xor/x86/xor_arch.h

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/x86/xor_arch.h`
- x86 XOR init policy: force AVX when available with OSXSAVE, else register SSE variants, else MMX, else generic scalar implementations.
- This file is the main x86 feature gatekeeper via `boot_cpu_has()` and `CONFIG_X86_64`. Study note: AVX is forced, but SSE/MMX are benchmarked among themselves rather than forced.
