# Research: sources/bpf-next/arch/powerpc/kernel/idle_book3s.S

Source group: `group-000820-3e1ef571f66d`
Grouped report: `Docs/researches/groups/group-000820-3e1ef571f66d_research.md`

## `sources/bpf-next/arch/powerpc/kernel/idle_book3s.S`
Purpose: Book3S idle entry/exit helpers for stop/nap/sleep/winkle states that may preserve or lose GPRs, plus Power4 nap support. Important symbols are `isa300_idle_stop_noloss`, `isa300_idle_stop_mayloss`, `idle_return_gpr_loss`, `isa206_idle_insn_mayloss`, `power4_idle_nap`, and `power4_idle_nap_return`; config gates the ISA 3.0 stop helpers with `CONFIG_PPC_P7_NAP` and Power4 nap with `CONFIG_PPC_970_NAP`. Integration is with PACA stack save slots, PSSCR or classic idle opcodes, `_TLF_NAPPING`, and higher-level C code that saves/restores non-GPR state; study risks are the mixed wakeup models (EC=0 vs SRESET), real-mode entry requirement for ISA 2.06 idle instructions, and red-zone register saves that assume very tight control flow.
