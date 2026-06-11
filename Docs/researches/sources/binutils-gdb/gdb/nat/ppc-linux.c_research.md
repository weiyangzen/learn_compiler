# Research: sources/binutils-gdb/gdb/nat/ppc-linux.c

Source group: `group-000334-ff4997df12fa`
Grouped report: `Docs/researches/groups/group-000334-ff4997df12fa_research.md`

## `sources/binutils-gdb/gdb/nat/ppc-linux.c`
Purpose: determine PowerPC Linux inferior word size, especially on 64-bit hosts debugging mixed 32/64-bit inferiors. Important symbols: `ppc64_host_hwcap` reads `AT_HWCAP` via `getauxval` or `/proc/self/auxv`; `ppc64_64bit_inferior_p` interprets MSR differently for Book III-S vs Book III-E; `ppc_linux_target_wordsize` peeks `PT_MSR` via `ptrace`. Integration: feeds ABI/register layout decisions elsewhere in the PPC native backend. Risks/study notes: only `__powerpc64__` builds perform the MSR path; host HWCAP, not inferior metadata, decides which MSR bit interpretation to use; failure to read MSR silently leaves the default 4-byte word size.
