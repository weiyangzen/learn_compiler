# Research: sources/bpf-next/arch/x86/lib/insn-eval.c

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/lib/insn-eval.c`
High-level x86 instruction semantic helpers: segment override/default resolution, descriptor lookup, effective-address computation for 16/32/64-bit modes, instruction fetch from user memory, decoding from `pt_regs`, MMIO access classification, and conservative NOP recognition. Important exported APIs include `insn_has_rep_prefix()`, `pt_regs_offset()`, `insn_get_seg_base()`, `insn_get_code_seg_params()`, `insn_get_addr_ref()`, `insn_fetch_from_user[_inatomic]()`, `insn_decode_from_regs()`, `insn_decode_mmio()`, and `insn_is_nop()`. Dependencies span descriptor tables/LDT, MSRs, `pt_regs`, the decoder tables from `inat`, and many mode-specific architectural rules. Risks/study notes: this is dense and stateful; segment semantics, vm86/protected/long-mode differences, and ModRM/SIB edge cases are easy places for latent bugs.
