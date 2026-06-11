# Research: sources/binutils-gdb/gdb/nat/aarch64-gcs-linux.h

Source group: `group-000332-760403e3e742`
Grouped report: `Docs/researches/groups/group-000332-760403e3e742_research.md`

## `sources/binutils-gdb/gdb/nat/aarch64-gcs-linux.h`
- Purpose: Linux-native compatibility header for AArch64 Guarded Control Stack support.
- Important symbols/config: `HWCAP_GCS` fallback and fallback `struct user_gcs` when kernel headers do not provide it.
- Dependencies/integration: depends on `<asm/hwcap.h>` and `<asm/ptrace.h>`; intended for ptrace note/regset handling elsewhere.
- Risks/study notes: the locally defined `user_gcs` must match kernel ABI exactly; header drift would become a binary-compatibility problem.
