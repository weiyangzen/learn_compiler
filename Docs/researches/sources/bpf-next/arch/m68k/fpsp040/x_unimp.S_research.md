# Research: sources/bpf-next/arch/m68k/fpsp040/x_unimp.S

Source group: `group-000756-3aebb99b2787`
Grouped report: `Docs/researches/groups/group-000756-3aebb99b2787_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/x_unimp.S`
Primary unimplemented-instruction entry: validate the short `fsave` frame, clear user FP status/control state, fetch operands with `get_op`, execute with `do_func`, optionally store with `sto_res`, and then finish through `gen_except`. It depends on `fpsp_fmt_error` and almost the whole FPSP execution pipeline; integration-wise this is the main emulation entry point, and the notable study detail is that it deliberately zeroes live FPCR/FPSR state before software execution to emulate hardware-side exception collection.
