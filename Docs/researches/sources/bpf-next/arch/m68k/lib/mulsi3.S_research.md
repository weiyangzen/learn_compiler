# Research: sources/bpf-next/arch/m68k/lib/mulsi3.S

Source group: `group-000763-70319ecea3ef`
Grouped report: `Docs/researches/groups/group-000763-70319ecea3ef_research.md`

## `sources/bpf-next/arch/m68k/lib/mulsi3.S`
Implements exported `__mulsi3`, a software 32-bit multiply using 16-bit partial products from stack-passed operands. The code differs slightly for ColdFire (`addl` vs `addw`) and reconstructs the 32-bit result with `swap`/`clrw`. This is low-level compiler support, so ABI details like argument stack offsets and register clobbers are the main study points.
