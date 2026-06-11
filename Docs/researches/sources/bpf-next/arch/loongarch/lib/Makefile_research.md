# Research: sources/bpf-next/arch/loongarch/lib/Makefile

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/lib/Makefile`
- Purpose: selects LoongArch-specific library/runtime objects for arch code and compiler helper support.
- Important configuration: `lib-y` always builds delay/uaccess/TLB/unaligned helpers; `CONFIG_32BIT` adds `bswapsi.o` and `bswapdi.o`; `CONFIG_64BIT` adds optimized memory routines and checksum; `CONFIG_ARCH_SUPPORTS_INT128` adds `tishift.o`; `CONFIG_FUNCTION_ERROR_INJECTION` adds `error-inject.o`.
- Integration: this is the build contract tying compiler-emitted helper symbols and arch runtime primitives into vmlinux.
- Risks/study notes: missing an object here typically surfaces as unresolved compiler builtins or slower generic fallbacks.
