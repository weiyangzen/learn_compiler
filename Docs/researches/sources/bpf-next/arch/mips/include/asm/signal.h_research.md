# Research: sources/bpf-next/arch/mips/include/asm/signal.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/signal.h`
- Purpose: MIPS architecture signal wrapper around UAPI plus ABI-specific helpers and declarations for FP context save/restore and resume handling.
- Important symbols/configuration: `sig_uses_siginfo(ka, abi)` varies with `CONFIG_MIPS32_O32`, `CONFIG_64BIT`, and `CONFIG_TRAD_SIGNALS`; exports `protected_save_fp_context`, `protected_restore_fp_context`, and `do_notify_resume`.
- Integration: central include for arch signal internals; determines whether legacy handlers receive `siginfo`.
- Risks/study notes: `sig_uses_siginfo` is policy-sensitive and config-sensitive, so behavior differs across kernel builds. This is easy to misread because on many non-o32 cases it always returns true.
