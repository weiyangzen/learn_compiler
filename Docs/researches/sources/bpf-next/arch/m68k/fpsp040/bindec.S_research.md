# Research: sources/bpf-next/arch/m68k/fpsp040/bindec.S

Source group: `group-000754-099e53657a8a`
Grouped report: `Docs/researches/groups/group-000754-099e53657a8a_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/bindec.S`
Packed-decimal conversion from extended-precision binary input to BCD string form. Key entry points are `bindec` and helper branch target `sc_mul`; the routine normalizes denormals, estimates decimal exponent (`ILOG`), chooses power-of-ten tables/rounding modes, scales and rounds, converts mantissa/exponent through `binstr`, and writes sign/exponent fields into `FP_SCR1`. Integration role is FPSP decimal formatting support; risks are high algorithmic complexity, many scratch-frame dependencies from `fpsp.h`, and correctness sensitivity around denormal handling and rounding-table selection.
