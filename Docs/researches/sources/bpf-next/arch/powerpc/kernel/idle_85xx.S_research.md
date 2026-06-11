# Research: sources/bpf-next/arch/powerpc/kernel/idle_85xx.S

Source group: `group-000820-3e1ef571f66d`
Grouped report: `Docs/researches/groups/group-000820-3e1ef571f66d_research.md`

## `sources/bpf-next/arch/powerpc/kernel/idle_85xx.S`
Purpose: e500 32-bit idle implementation, with a simple `wait` loop for `CONFIG_PPC_E500MC` and HID0 NAP/DOZE programming for earlier parts. Important symbols are `e500_idle` and `power_save_ppc32_restore`; config selects either the `wrteei`/`wait` loop or the HID0-based low-power entry that may flush L1 before NAP. Integration is with `_TLF_NAPPING`, `powersave_nap`, and exception-return fixup that rewrites `_NIP` to `blr`; risks are split semantics across CPU families and reliance on wakeup exceptions to escape otherwise infinite loops.
