# Research: sources/bpf-next/arch/xtensa/platforms/iss/include/platform/simcall-iss.h

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/platforms/iss/include/platform/simcall-iss.h`
- Purpose: low-level simulator host-call ABI for the ISS-native backend.
- Key symbols/config: defines simulator service numbers including special argv/argc setup calls; `__simc()` issues the `simcall` instruction with arguments in `a2`-`a5` and returns `errno` from `a3`.
- Dependencies/integration: selected via `CONFIG_XTENSA_SIMCALL_ISS` and wrapped by `simcall.h`.
- Risks/study notes: host API is simulator-specific and not Linux-syscall compatible beyond rough naming. Like GDBIO, `errno` is a translation-unit static, not process-global libc state.
