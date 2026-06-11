# Research: sources/binutils-gdb/gdb/ppc-fbsd-tdep.c

Source group: `group-000336-7c812df3252a`
Grouped report: `Docs/researches/groups/group-000336-7c812df3252a_research.md`

## `sources/binutils-gdb/gdb/ppc-fbsd-tdep.c`
Purpose: FreeBSD PowerPC target description layer: regset layouts, sigtramp unwinding, ABI initialization, core-note section mapping, return-value policy, and TLS address resolution.

Important symbols/configuration:
- Static `ppc_reg_offsets` tables for 32-bit and 64-bit FreeBSD layouts.
- Regset singletons:
  - `ppc32_fbsd_gregset`, `ppc64_fbsd_gregset`
  - `ppc32_fbsd_fpregset`
  - accessors `ppc_fbsd_gregset`, `ppc_fbsd_fpregset`
- `ppcfbsd_iterate_over_regset_sections`: maps `.reg` / `.reg2` core sections to regsets and sizes.
- Sigtramp unwinding:
  - `ppcfbsd_sigtramp_frame_sniffer`
  - `ppcfbsd_sigtramp_frame_cache`
  - `..._this_id`, `..._prev_register`
  - `ppcfbsd_sigtramp_frame_unwind`
- ABI hooks:
  - `ppcfbsd_return_value`
  - `ppcfbsd_get_thread_local_address`
  - `ppcfbsd_init_abi`
- `INIT_GDB_FILE (ppcfbsd_tdep)`: OSABI registration.

Dependencies:
- PPC generic/64-bit tdep layers, FreeBSD ABI helpers, SVR4 solib hooks, frame-unwind/trad-frame machinery, ELF/core infrastructure.

Integration role:
- Defines how FreeBSD PPC binaries/core files are interpreted by GDB at the architecture layer.
- Native code (`ppc-fbsd-nat.c`) depends on the regset accessors declared here.

Risks:
- Sigtramp detection is instruction-pattern based (`li r0,SYS_sigreturn`; `sc`) and keyed by hardcoded page/offset assumptions.
- TLS lookup uses fixed offsets and register numbers split by word size.
- 32-bit and 64-bit paths differ materially in trampoline, solib, and function-pointer handling.

Study notes:
- The regset offsets are ABI-critical; this file is the authoritative mapping for FreeBSD PPC register notes.
- The sigtramp logic is a good example of unwinders built from kernel/userland ABI contracts rather than symbols.
