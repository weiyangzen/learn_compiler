# Research: sources/bpf-next/arch/x86/include/asm/cfi.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/cfi.h`
- Purpose: documents and exposes x86 Clang CFI / kCFI / FineIBT support model.
- Important symbols: `enum cfi_mode`, global `cfi_mode`, optional `cfi_bhi`, `CFI_OFFSET`, `cfi_get_offset()`, `cfi_get_func_hash()`, `cfi_get_func_arity()`, `decode_fineibt_insn()`, `CFI_NOSEAL`.
- Dependencies/integration: coupled to `asm/ibt.h`, trap handling, and runtime alternative patching for FineIBT.
- Risks/study notes: the long comment is essential study material because it explains binary layout transformations around function entry; offsets and sealing semantics matter for indirect-call tooling and BPF/kernel control-flow hardening.
