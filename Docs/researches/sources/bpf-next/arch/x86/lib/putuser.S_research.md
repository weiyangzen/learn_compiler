# Research: sources/bpf-next/arch/x86/lib/putuser.S

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/lib/putuser.S`
- Purpose: Assembly implementations of `__put_user_*` primitives for 1/2/4/8-byte user stores with checked and nocheck forms.
- Important symbols: `__put_user_{1,2,4,8}`, `__put_user_nocheck_*`, `check_range` macro, `ASM_STAC`/`ASM_CLAC`, and `__put_user_handle_exception`.
- Dependencies/integration: Tied to SMAP handling, task size rules, exception tables (`_ASM_EXTABLE_UA`), and inline asm callers that expect the nonstandard calling convention.
- Risks/study notes: Error is returned in `%ecx`, not the usual ABI register. Range checking differs on 64-bit vs 32-bit builds, and correctness depends on paired exception-table entries for every faultable store.
