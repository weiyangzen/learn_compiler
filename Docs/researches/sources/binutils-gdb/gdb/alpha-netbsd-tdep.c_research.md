# Research: sources/binutils-gdb/gdb/alpha-netbsd-tdep.c

Source group: `group-000277-a31ddcd18806`
Grouped report: `Docs/researches/groups/group-000277-a31ddcd18806_research.md`

## `sources/binutils-gdb/gdb/alpha-netbsd-tdep.c`
- Purpose: NetBSD/Alpha ABI support for core-note register decoding, signal trampoline detection, and software single-step selection.
- Important symbols: `alphanbsd_supply_gregset` handles modern ELF core `.reg`; `alphanbsd_aout_supply_gregset` handles older combined a.out-style register layouts with a GDB-to-trapframe `regmap`; `alphanbsd_supply_fpregset` supplies FP regs and `FPCR`; `alphanbsd_sigtramp_offset` matches a fixed 4-instruction sigreturn sequence.
- Dependencies: Alpha common tdep, BSD Alpha helpers, NetBSD ABI init (`nbsd_init_abi`), SVR4 solib ops, `target_read_memory`, regcache raw supply.
- Integration role: `alphanbsd_init_abi` enables software single-step via `alpha_software_single_step`, registers sigtramp hooks in `alpha_gdbarch_tdep`, and exposes NetBSD core-note sections via `alphanbsd_iterate_over_regset_sections`.
- Risks: `alphanbsd_sigcontext_addr` is explicitly marked inaccurate for some NetBSD/alpha versions; mixed old/new core layout handling depends on size heuristics, so malformed notes could be misclassified.
- Study notes: unlike Linux, NetBSD detection reads literal bytes rather than decoded instructions, reflecting a fixed trampoline blob strategy.
