# Research: sources/binutils-gdb/gdbserver/linux-ppc-tdesc-init.h

Source group: `group-000408-15fd13277b37`
Grouped report: `Docs/researches/groups/group-000408-15fd13277b37_research.md`

## `sources/binutils-gdb/gdbserver/linux-ppc-tdesc-init.h`
- Purpose: Shared PPC target-description ABI between `gdbserver` and the in-process agent.
- Important symbols/config:
  - `enum ppc_linux_tdesc` is the compact wire/ABI identifier for PPC register-set variants: base, Altivec, VSX, ISA 2.05/2.07, HTM, and `E500`.
  - Declares `init_registers_*` functions for all auto-generated PowerPC target descriptions, guarded by build mode (`__powerpc64__`, `IN_PROCESS_AGENT`).
- Dependencies/integration:
  - Included by both server-side and IPA-side PPC low files.
  - The enum values are stable ABI, not just internal constants.
- Integration role:
  - Lets gdbserver communicate “which PPC tdesc is active” to IPA without sending a full description.
  - Centralizes declarations for auto-generated tdesc initialization functions.
- Risks/study notes:
  - `PPC_TDESC_CELL` is intentionally retained though unused, to avoid ABI renumbering.
  - Conditional declarations mean some tdatas are only visible in specific build modes; caller assumptions must match compile target.
