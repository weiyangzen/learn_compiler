# Research: sources/bpf-next/arch/m68k/fpsp040/binstr.S

Source group: `group-000754-099e53657a8a`
Grouped report: `Docs/researches/groups/group-000754-099e53657a8a_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/binstr.S`
Helper that converts a 64-bit binary fraction in `d2:d3` into packed BCD digits at `a0`. It repeatedly multiplies by 10 using `*8 + *2`, extracts the generated decimal digit, and stores nibbles bytewise; it depends only on register protocol documented in comments and FPSP scratch layout expectations. Integration is a core subroutine used by decimal conversion paths like `bindec`; main risk is opaque bit-level assembly that assumes exact caller setup.
