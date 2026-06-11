# Research: sources/binutils-gdb/gdb/nat/aarch64-mte-linux-ptrace.h

Source group: `group-000332-760403e3e742`
Grouped report: `Docs/researches/groups/group-000332-760403e3e742_research.md`

## `sources/binutils-gdb/gdb/nat/aarch64-mte-linux-ptrace.h`
- Purpose: declarations and fallback constants for AArch64 MTE ptrace support.
- Important symbols/config: `HWCAP2_MTE`, `PTRACE_PEEKMTETAGS`, `PTRACE_POKEMTETAGS`, `AARCH64_MTE_TAGS_MAX_SIZE`, `enum class aarch64_memtag_type`, and fetch/store declarations.
- Dependencies/integration: provides compile-time compatibility with older kernel headers and the public interface for native MTE tag I/O.
- Risks/study notes: feature macros only guarantee the code can compile; callers still need runtime detection of actual regset/ptrace availability.
