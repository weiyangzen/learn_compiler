# Research: sources/binutils-gdb/gdb/mips-netbsd-tdep.c

Source group: `group-000331-9266fdea9766`
Grouped report: `Docs/researches/groups/group-000331-9266fdea9766_research.md`

## `sources/binutils-gdb/gdb/mips-netbsd-tdep.c`
- Purpose: NetBSD/MIPS ABI support for regsets/core notes, native register marshaling, longjmp target recovery, register accessibility policy, solib layout, and OS ABI initialization.
- Important symbols: `MIPSNBSD_NUM_GREGS`/`MIPSNBSD_NUM_FPREGS`; `mipsnbsd_supply_gregset` and `mipsnbsd_supply_fpregset` decode `.reg`/`.reg2`; `mipsnbsd_supply_reg`/`fill_reg` and `mipsnbsd_supply_fpreg`/`fill_fpreg` are used by native ptrace code.
- Register accessibility policy: `mipsnbsd_cannot_fetch_register` and `mipsnbsd_cannot_store_register` block `$zero` and `fp_implementation_revision`; native supply helpers honor these hooks by supplying `NULL` for unreadable registers.
- Longjmp/shared-library support: `mipsnbsd_get_longjmp_target` reads the saved PC from `jmp_buf` based on `mips_isa_regsize`; `mips_nbsd_ilp32_svr4_solib_ops` and `mips_nbsd_lp64_svr4_solib_ops` override `link_map` offsets for NetBSD/MIPS.
- Core-note behavior: `mipsnbsd_gregset` is marked `REGSET_VARIABLE_SIZE`, and `mipsnbsd_supply_gregset` can consume FP state appended after GPRs if the note is oversized.
- Dependencies: NetBSD generic ABI hooks, MIPS tdep APIs, regset/regcache infrastructure, and SVR4 solib support.
- Risks: the optional appended-FP-in-`.reg` behavior depends on note size and could hide malformed note layouts; the disabled `#if 0` sigtramp detector documents an approach that is not active, so signal unwinding support here is limited to what generic mechanisms provide.
- Study notes: compared with Linux/FreeBSD, NetBSD support is simpler and leans on shared register numbering matching the kernel ptrace structs.
