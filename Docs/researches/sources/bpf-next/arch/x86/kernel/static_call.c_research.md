# Research: sources/bpf-next/arch/x86/kernel/static_call.c

Source group: `group-000932-e2e6afcdab61`
Grouped report: `Docs/researches/groups/group-000932-e2e6afcdab61_research.md`

## `sources/bpf-next/arch/x86/kernel/static_call.c`
- Purpose: x86 text patching backend for static calls, converting call sites and trampolines among `CALL`, `NOP`, `JMP`, `RET`, and conditional-branch forms.
- Important symbols/config: `arch_static_call_transform()`, `__static_call_transform()`, `__static_call_update_early()`, optional `__static_call_fixup()` under `CONFIG_MITIGATION_RETHUNK`; signature bytes `tramp_ud`, `xor5rax`, `warninsn`.
- Dependencies: text patching (`text_poke_early`, `smp_text_poke_single`), call thunk translation, rethunk policy, boot-time code generation helpers.
- Integration role: low-level implementation behind generic static-call infrastructure, with special instruction encodings for null returns and warning trampolines.
- Risks/study notes: validation is strict and BUGs on unexpected opcodes because corruption here is fatal; boot/module-init paths use early patching while runtime uses synchronized text poke; trampoline signature matching is binary-format-sensitive.
