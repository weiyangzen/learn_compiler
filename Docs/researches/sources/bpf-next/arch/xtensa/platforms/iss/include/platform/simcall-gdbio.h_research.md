# Research: sources/bpf-next/arch/xtensa/platforms/iss/include/platform/simcall-gdbio.h

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/platforms/iss/include/platform/simcall-gdbio.h`
- Purpose: low-level simulator host-call ABI for the GDBIO backend.
- Key symbols/config: syscall numbers are negative; `__simc()` marshals arguments into specific Xtensa registers and triggers `break 1, 14`, returning result in `a2` and `errno` from `a3`.
- Dependencies/integration: selected via `CONFIG_XTENSA_SIMCALL_GDBIO`, then wrapped by `simcall.h`.
- Risks/study notes: `static int errno;` here is a header-level global per translation unit, not libc `errno`. Register assignment is backend-specific and ABI-critical.
