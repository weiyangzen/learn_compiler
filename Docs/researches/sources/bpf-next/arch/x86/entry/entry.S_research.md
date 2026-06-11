# Research: sources/bpf-next/arch/x86/entry/entry.S

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/entry/entry.S`
Purpose: shared low-level entry support for both 32-bit and 64-bit x86, mainly mitigation helpers and exported entry-related symbols.

Important symbols/configuration: defines `write_ibpb`, `__WARN_trap`, the disguised `x86_verw_sel` operand in `.entry.text`, and emits `warn_thunk_thunk` via `THUNK`. It also exports `__ref_stack_chk_guard` under stack protector + SMP conditions to work around Clang TLS stack cookie codegen issues.

Dependencies/integration: includes [calling.h] and numerous asm headers for speculation mitigations and unwind support. `write_ibpb` and `x86_verw_sel` are exported for KVM use.

Risks/study notes: this file is small but security-sensitive; each symbol exists to preserve correct behavior across mitigation, unwinding, and toolchain edge cases. The section placement (`.noinstr.text`, `.entry.text`) is operationally significant.
