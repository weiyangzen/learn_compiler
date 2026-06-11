# Research: sources/bpf-next/arch/mips/kernel/unaligned.c

Source group: `group-000790-b869ddd318a1`
Grouped report: `Docs/researches/groups/group-000790-b869ddd318a1_research.md`

## `sources/bpf-next/arch/mips/kernel/unaligned.c`
- Purpose: address error (`ADE`) handler for MIPS that emulates many unaligned load/store instructions in software for normal MIPS, microMIPS, and MIPS16e paths, then advances EPC or signals `SIGBUS`/`SIGSEGV`/`SIGILL`.
- Important symbols/config: `do_ade()`, `emulate_load_store_insn()`, `emulate_load_store_microMIPS()`, `emulate_load_store_MIPS16e()`, debugfs knobs `unaligned_instructions` and `unaligned_action`; behavior is heavily gated by `CONFIG_64BIT`, `CONFIG_EVA`, `CONFIG_MIPS_FP_SUPPORT`, `CONFIG_CPU_HAS_MSA`, `CONFIG_MACH_INGENIC`.
- Dependencies/integration: depends on instruction decode unions from `asm/inst.h`, branch helpers (`compute_return_epc`, `MIPS16e_compute_return_epc`, `mm_isBranchInstr`), access helpers/macros (`LoadW`, `StoreDW`, EVA variants), FPU/MSA emulators, `fixup_exception()`, and signal delivery helpers. `do_ade()` is the architecture exception entrypoint.
- Risks/study notes: semantics differ by ISA mode and config; many opcodes intentionally reject emulation to preserve semantics. Fault rollback restores `cp0_epc` and `$31`, so branch-delay handling is central. Review partial-store TODOs, 32-bit-kernel handling of 64-bit ops, and MSA preemption loops if modifying.
