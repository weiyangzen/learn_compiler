# Research: sources/bpf-next/arch/x86/lib/getuser.S

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/lib/getuser.S`
Low-level `__get_user_*` and `__get_user_nocheck_*` assembly entry points for 1/2/4/8-byte user reads. Important mechanics are `check_range` (with runtime `USER_PTR_MAX` on x86-64), `ASM_STAC/CLAC`, optional speculation barrier for nocheck variants, `UACCESS` extable-wrapped loads, and common exception path `__get_user_handle_exception` returning `-EFAULT` and zero value. Integration role is the ABI-critical backend for inline user-access macros. Risks/study points: return convention is unusual (`eax` error, `edx`/`ecx` data), and range-check/nocheck semantics differ intentionally.
