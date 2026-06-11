# Research: sources/binutils-gdb/gdb/nat/amd64-linux-siginfo.h

Source group: `group-000333-478c15ea55de`
Grouped report: `Docs/researches/groups/group-000333-478c15ea55de_research.md`

## `sources/binutils-gdb/gdb/nat/amd64-linux-siginfo.h`
- Purpose: declares amd64 siginfo fixup modes and the common conversion entry point used by native Linux amd64 code.
- Important symbols/configuration: `enum amd64_siginfo_fixup_mode` with `FIXUP_32` and `FIXUP_X32`; `amd64_linux_siginfo_fixup_common`.
- Dependencies/integration: includes `<signal.h>` and uses `gdb_byte *` for the inferior buffer; comments explain the native-layout intermediate representation used by the `.c` file.
- Risks/study notes: the public contract is direction-sensitive (`native` vs inferior buffer) and depends on the caller selecting the correct mode for the inferior ABI.
