# Research: sources/bpf-next/arch/x86/include/asm/asm.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/asm.h`
- Purpose: foundational macro layer for x86 inline asm and pure assembly, plus exception-table emission helpers and call-safe constraints.
- Important symbols: stringification helpers `__ASM_FORM*`, size selectors `__ASM_SIZE`, register aliases `_ASM_AX` etc., RIP-relative helper `_ASM_RIP`, exception macros `_ASM_EXTABLE*`, `ASM_OUTPUT`, `ASM_INPUT`, `ASM_CALL_CONSTRAINT`, `rip_rel_ptr()`, `EAX_EDX_*`.
- Dependencies/integration: shared across most low-level x86 code; exception-table macros rely on `EXTABLE_SIZE` and fixup types; call constraint supports objtool/frame-pointer correctness.
- Risks/study notes: this header is ABI-shaping for inline asm conventions; many other headers rely on its operand packaging, especially alternative patching and exception-fixup emitters.
