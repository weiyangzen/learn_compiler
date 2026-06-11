# Research: sources/binutils-gdb/gdb/nat/aarch64-scalable-linux-ptrace.h

Source group: `group-000332-760403e3e742`
Grouped report: `Docs/researches/groups/group-000332-760403e3e742_research.md`

## `sources/binutils-gdb/gdb/nat/aarch64-scalable-linux-ptrace.h`
- Purpose: public native interface for AArch64 scalable-extension ptrace support.
- Important symbols/config: fallback `HWCAP2_SME`/`HWCAP2_SME2`, `HAS_SVE_STATE`, state/header read-write APIs, VQ/SVQ helpers, and reg-buffer copy helpers for SVE/ZA/ZT.
- Dependencies/integration: shared by native AArch64 register code; depends on Linux ptrace and scalable-sigcontext definitions.
- Risks/study notes: the API surface is large and stateful; callers must preserve the ordering assumptions encoded by the implementation, especially “set vector length before reading/writing payload buffers.” The header exposes both raw regset transport and higher-level regcache marshaling, which is a useful map for studying the scalable-state stack.
