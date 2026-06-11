# Research: sources/binutils-gdb/gdb/or1k-linux-tdep.c

Source group: `group-000335-00fc19d11f52`
Grouped report: `Docs/researches/groups/group-000335-00fc19d11f52_research.md`

## `sources/binutils-gdb/gdb/or1k-linux-tdep.c`
Purpose: Linux/OR1K ABI layer for core-file regsets, solib/TLS hooks, signal trampoline unwinding, and OSABI registration. Important symbols: `or1k_linux_gregmap`, `or1k_linux_gregset`, `or1k_linux_iterate_over_regset_sections`, `or1k_linux_sigframe`, `or1k_linux_sigframe_init`, `or1k_linux_init_abi`. Dependencies/integration: sits on top of generic OR1K tdep plus Linux SVR4/glibc helpers, `tramp_frame` unwinding, target descriptions, and regset iteration for core dumps. Risks/study notes: sigframe layout constants are ABI-sensitive and hard-coded; mismatch with kernel `rt_sigframe/ucontext/sigcontext` layout would break unwinding.
