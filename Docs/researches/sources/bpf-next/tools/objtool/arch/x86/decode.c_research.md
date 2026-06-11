# Research: sources/bpf-next/tools/objtool/arch/x86/decode.c

Source group: `group-004434-96090825242a`
Grouped report: `Docs/researches/groups/group-004434-96090825242a_research.md`

## `sources/bpf-next/tools/objtool/arch/x86/decode.c`
- Purpose: Full x86/x86-64 decoder for control-flow classification, stack-op extraction, relocation adjustment, retpoline/rethunk identification, and ORC hint register decoding.
- Important symbols: `arch_decode_instruction()`, `arch_insn_adjusted_addend()`, `arch_adjusted_addend()`, `arch_jump_destination()`, `arch_pc_relative_reloc()`, `arch_decode_hint_reg()`, `arch_is_retpoline()`, `arch_is_rethunk()`, `arch_is_embedded_insn()`.
- Dependencies: Inlines kernel x86 decoder sources (`inat.c`, `insn.c`), uses ORC types, x86 reloc constants, and objtool core stack-op/CFI machinery.
- Integration role: This is the richest backend and effectively defines most generic stack-validation expectations in `check.c`, especially around pushes/pops, frame pointers, DRAP, STAC/CLAC, ENDBR, retpolines, and switch-table decoding support.
- Risks: Stack-op extraction intentionally ignores many encodings, VEX instructions are skipped wholesale, and several heuristics are special-cased (`pv_ops`, `notrack`, `iret` self-loops, weird kCFI patterns). Incorrect decoding here cascades into false unwind/CFG diagnostics.
- Study notes: `ADD_OP`-built stack ops are the key contract with `check.c`; the generic validator understands only the abstract operations emitted here, not raw opcodes.
