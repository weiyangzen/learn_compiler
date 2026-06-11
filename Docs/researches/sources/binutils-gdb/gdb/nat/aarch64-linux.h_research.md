# Research: sources/binutils-gdb/gdb/nat/aarch64-linux.h

Source group: `group-000332-760403e3e742`
Grouped report: `Docs/researches/groups/group-000332-760403e3e742_research.md`

## `sources/binutils-gdb/gdb/nat/aarch64-linux.h`
- Purpose: declarations for AArch64 Linux-native helpers plus a 32-bit-compatible `compat_siginfo_t` layout.
- Important symbols/config: `compat_*` typedefs, `compat_siginfo_t`, convenience field macros like `cpt_si_pid`, and declarations for thread hooks/TLS helpers.
- Dependencies/integration: consumed by Linux-native AArch64 files and MTE code; the compat siginfo layout mirrors what mixed-bitness debug paths need.
- Risks/study notes: the hand-written compat siginfo union is ABI-critical and platform-specific. The header exposes `arch_lwp_info` consumers without defining the struct itself, so include order matters across native files.
