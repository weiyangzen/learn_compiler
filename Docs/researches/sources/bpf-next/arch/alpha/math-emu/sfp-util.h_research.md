# Research: sources/bpf-next/arch/alpha/math-emu/sfp-util.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/alpha/math-emu/sfp-util.h`
Alpha-specific glue for GNU soft-fp. It defines multiword arithmetic helpers, wires `udiv_qrnnd` to the assembly `__udiv_qrnnd`, forces normalization requirements, maps `abort()` to `goto bad_insn`, and hardcodes little-endian byte order for soft-fp. Integration role is making generic soft-fp macros compile against Alpha kernel conventions; risk is that `abort()` is nonstandard control flow and assumes callers provide a `bad_insn` label.
