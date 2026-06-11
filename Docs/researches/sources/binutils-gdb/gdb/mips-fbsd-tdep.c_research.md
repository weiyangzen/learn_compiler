# Research: sources/binutils-gdb/gdb/mips-fbsd-tdep.c

Source group: `group-000331-9266fdea9766`
Grouped report: `Docs/researches/groups/group-000331-9266fdea9766_research.md`

## `sources/binutils-gdb/gdb/mips-fbsd-tdep.c`
- Purpose: FreeBSD/MIPS GDB target support for core-file regsets, signal-trampoline unwinding, shared-library resolver skipping, and OS ABI initialization.
- Important symbols: `MIPS_FBSD_NUM_GREGS`/`MIPS_FBSD_NUM_FPREGS` define kernel regset sizes; `mips_fbsd_supply_*` and `mips_fbsd_collect_*` convert between FreeBSD `struct reg`/`struct fpreg` layouts and GDB `regcache`; `mips_fbsd_iterate_over_regset_sections` exposes `.reg` and `.reg2` note layouts.
- Signal handling: three trampoline descriptors (`mips_fbsd_sigframe`, `mipsn32_fbsd_sigframe`, `mips64_fbsd_sigframe`) model O32/N32/N64 sigreturn stubs via hard-coded instruction words and ABI-specific `ucontext_t` offsets; `mips_fbsd_sigframe_init`/`mips64_fbsd_sigframe_init` reconstruct saved registers from signal frames.
- Shared-library integration: `mips_fbsd_skip_solib_resolver` special-cases `_mips_rtld_bind`; `mips_fbsd_ilp32_solib_ops` and `mips_fbsd_lp64_solib_ops` override `fetch_link_map_offsets` because FreeBSD/MIPS `link_map` adds `l_off`.
- Dependencies: core GDB arch/regcache APIs, MIPS register numbering from `mips-tdep.h`, FreeBSD generic hooks from `fbsd-tdep.h`, SVR4 solib machinery from `solib-svr4.h`.
- Risks: offsets and instruction constants are ABI- and kernel-layout-sensitive; FIR handling intentionally suppresses zero values for older kernels, so a future kernel using zero legitimately would be misread; regset loops assume register numbering is contiguous through `pc`.
- Study notes: this file is the FreeBSD-side analogue of Linux/NetBSD MIPS tdep code, but it is more focused on regset/core and sigtramp decoding than native ptrace.
