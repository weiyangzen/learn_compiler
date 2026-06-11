# Research: sources/binutils-gdb/gdbserver/linux-mips-low.cc

Source group: `group-000408-15fd13277b37`
Grouped report: `Docs/researches/groups/group-000408-15fd13277b37_research.md`

## `sources/binutils-gdb/gdbserver/linux-mips-low.cc`
- Purpose: MIPS `gdbserver` low layer for Linux. It selects the active target description, maps registers between GDB regcache and Linux `ptrace`, handles software breakpoints, TLS lookup for `libthread_db`, and manages hardware watchpoints across processes/threads.
- Important symbols/config:
  - `mips_target : linux_process_target` overrides register access, PC get/set, breakpoint/watchpoint hooks, and fork/thread lifecycle hooks.
  - `mips_regmap`/`mips_dsp_regmap`, `mips_dsp_regset_bitmap`, `mips_num_regs`, `mips_dsp_num_regs` define ptrace-visible register layout.
  - `have_dsp` is a global feature probe cache; `mips_read_description` chooses `tdesc_mips_*` vs DSP variants by probing `DSP_CONTROL` with `PTRACE_PEEKUSER`.
  - `arch_process_info` caches watch register state and requested watchpoints; `arch_lwp_info` tracks per-thread “watch regs dirty”.
- Dependencies/integration:
  - Relies on `linux-low.h` base hooks, `nat/mips-linux-watch.h` helpers for watch register packing/probing, auto-generated MIPS target descriptions, and `gdb_proc_service.h` for `ps_get_thread_area`.
  - `initialize_low_arch` initializes all MIPS target descriptions and regset metadata; `the_linux_target` exports this backend to gdbserver.
- Integration role:
  - Watchpoints are process-global in the mirror/cache, but pushed lazily per-thread in `low_prepare_to_resume`.
  - Fork handling copies watch mirrors/list state so GDB’s fork model stays consistent across old/new kernels.
  - Register collection/supply helpers bridge 32-bit register views on 64-bit `ptrace` transfers and endian-specific FP/general regset packing.
- Risks/study notes:
  - `have_dsp` is global, so heterogeneous inferiors are not represented independently.
  - Many correctness paths depend on exact target-desc names (`"r0"`, `"pc"`, `"cause"`, etc.); regname drift would break behavior.
  - n32/64-bit ptrace width restrictions are handled explicitly; this file is a good reference for mixed-width register transport logic.
  - `low_stopped_data_addresses` only guesses watchpoint addresses because MIPS lacks low 3 bits in reported fault addresses.
