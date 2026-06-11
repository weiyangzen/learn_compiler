# Research: sources/bpf-next/arch/m68k/fpsp040/setox.S

Source group: `group-000755-c3af2beb39ce`
Grouped report: `Docs/researches/groups/group-000755-c3af2beb39ce_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/setox.S`
- Purpose: main `exp`/`expm1` implementation suite, including denormal variants `setoxd` and `setoxm1d`.
- Important symbols: `setox`, `setoxd`, `setoxm1`, `setoxm1d`, tables `EXPTBL`, constants `L2`, `EXPA*`, `EM1A*`, `EM1B*`, `HUGE`, `TINY`, scratch aliases `ADJFLAG`, `SCALE`, `ADJSCALE`, `SC`, `ONEBYSC`.
- Dependencies: external `t_frcinx`, `t_extdnrm`, `t_unfl`, `t_ovfl`; relies on `fpsp.h` scratch slots and saved FPCR in `d1`.
- Integration role: core transcendental engine reused directly (`scosh`) and indirectly from other functions. It performs table-based range reduction by multiples of `log2/64`, polynomial approximation, then scale reconstruction.
- Risks: large amount of numerical state is packed into scratch frame fields and live FP regs; the “adjusted scale” overflow-avoidance path for huge exponents is subtle; some extreme paths intentionally tail-call shared overflow/underflow helpers instead of finishing locally.
- Study notes: comments are unusually detailed and worth trusting; this is one of the central numerical kernels in the subset.
