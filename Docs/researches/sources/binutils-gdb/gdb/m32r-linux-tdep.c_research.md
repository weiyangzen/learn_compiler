# Research: sources/binutils-gdb/gdb/m32r-linux-tdep.c

Source group: `group-000327-8034c87e7a31`
Grouped report: `Docs/researches/groups/group-000327-8034c87e7a31_research.md`

## `sources/binutils-gdb/gdb/m32r-linux-tdep.c`
- Purpose: GNU/Linux OSABI layer for M32R, mainly signal-trampoline unwinding and core-file regset mapping.
- Important symbols: `m32r_linux_sigtramp_start`, `m32r_linux_rt_sigtramp_start`, `m32r_linux_pc_in_sigtramp`, `m32r_linux_sigtramp_frame_cache`, `m32r_linux_supply_gregset`, `m32r_linux_collect_gregset`, `m32r_linux_init_abi`.
- Signal handling: detects normal and RT trampolines by matching literal instruction bytes in inferior memory; unwinder reconstructs saved register addresses from Linux `sigcontext`.
- Regset/core support: `m32r_pt_regs_offset` maps Linux `pt_regs` layout to GDB regs; `PSW`/`CBR` and SP are synthesized similarly to native code; exposes only a `.reg` section of fixed size `4 * 28`.
- Dependencies: frame/unwind APIs, `trad-frame`, `linux-tdep`, `solib-svr4-linux`, `glibc-tdep`, `regset`, `m32r-tdep.h`.
- Integration role: `m32r_linux_init_abi` narrows register count for Linux native constraints, installs sigtramp unwinder, SVR4 solib hooks, regset iteration, and TLS resolver support.
- Risks: sigtramp detection is byte-pattern based and depends on readable stack memory; register-offset arrays are hard-coded against kernel headers and must stay aligned with ABI reality.
- Study notes: this file is the Linux-specific ABI overlay on top of generic M32R behavior from `m32r-tdep.c`.
