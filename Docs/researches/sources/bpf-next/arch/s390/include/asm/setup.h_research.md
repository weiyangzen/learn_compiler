# Research: sources/bpf-next/arch/s390/include/asm/setup.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/setup.h`
Boot/setup header containing fixed offsets (`PARMAREA`, startup offsets), `struct parmarea`, console-mode globals/macros, kdump/oldmem data, and low-level helpers like `gen_lpswe()`. Dependencies on `asm/lowcore.h`, `uapi/asm/setup.h`, and build-time assertions show this is part of the early boot ABI surface, where the hard-coded memory map and small-address `gen_lpswe()` check are the main study points.
