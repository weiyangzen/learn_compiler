# Research: sources/binutils-gdb/gdb/sh-linux-tdep.c

Source group: `group-000353-8ef49a53913c`
Grouped report: `Docs/researches/groups/group-000353-8ef49a53913c_research.md`

## `sources/binutils-gdb/gdb/sh-linux-tdep.c`
Purpose: GNU/Linux OSABI layer for Super-H targets.

Important symbols: `gregs_table` and `fpregs_table` describe `.reg` and `.reg2` corefile layouts; `sh_linux_sigtramp_cache` reconstructs signal trampoline register saves from stack layout; `sh_linux_sigreturn_init` and `sh_linux_rt_sigreturn_init` describe normal and realtime signal frames; `sh_linux_*_tramp_frame` encode instruction-pattern matchers; `sh_linux_init_abi` wires Linux solib/TLS/corefile/trampoline behavior into the SH architecture.

Dependencies: `sh-tdep.h`, Linux/solib helpers, `trad-frame`, `tramp-frame`, `glibc-tdep`, `gdbarch`.

Integration role: extends the generic SH architecture with Linux corefile register maps, shared-library conventions, TLS support, and signal-frame unwinding.

Risks: sigframe offsets are hard-coded ABI knowledge; instruction-pattern matching assumes specific Linux signal trampoline sequences; core regset sizes must stay aligned with kernel definitions.

Study notes: this is an OSABI adapter, not a full architecture file. Most SH semantics live in `sh-tdep.c`.
