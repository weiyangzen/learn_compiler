# Research: sources/binutils-gdb/gdb/mips-linux-nat.c

Source group: `group-000331-9266fdea9766`
Grouped report: `Docs/researches/groups/group-000331-9266fdea9766_research.md`

## `sources/binutils-gdb/gdb/mips-linux-nat.c`
- Purpose: Linux native target backend for MIPS, covering live register access, ptrace fallbacks, target-description selection, TLS access for `libthread_db`, and hardware watchpoints.
- Important symbols: `mips_linux_nat_target` overrides `fetch_registers`, `store_registers`, `register_u_offset`, `read_description`, watchpoint APIs, and `low_new_thread`; `have_ptrace_regsets` gates `PTRACE_GETREGS`/`GETFPREGS` use vs `PTRACE_PEEKUSER`.
- Register mapping: `mips_linux_register_addr` and `mips64_linux_register_addr` translate GDB regnums to Linux ptrace slots, explicitly marking non-storable or inaccessible registers with `-1`; wrappers `supply_*gregset`/`fill_*gregset` delegate actual packing/unpacking to `mips-linux-tdep.c`.
- DSP/watchpoint logic: DSP registers may exist outside main regsets and are fetched/stored via the base `linux_nat_trad_target`; watchpoint state is mirrored in `watch_mirror`, validated/read via `mips_linux_read_watch_registers`, and propagated to all LWPs with `PTRACE_SET_WATCH_REGS`.
- Target-description integration: `read_description` probes `DSP_CONTROL` with `PTRACE_PEEKUSER` and selects among `tdesc_mips*_linux` and DSP variants, matching what the ABI layer later expects.
- Dependencies: Linux nat framework, `mips-linux-watch.h`, ptrace constants from `<asm/ptrace.h>`, register layout helpers from `mips-linux-tdep.h`, and generic GDB inferior/LWP infrastructure.
- Risks: the global `have_ptrace_regsets` cache is process-wide, so one `EIO` downgrade affects all subsequent threads/inferiors; DSP support probing is cached in a static `have_dsp`; watchpoint bookkeeping is manual linked-list state and assumes successful synchronization across all threads.
- Study notes: this file is the live-process counterpart to `mips-linux-tdep.c`; regset serialization lives there, while ptrace policy and watchpoint plumbing live here.
