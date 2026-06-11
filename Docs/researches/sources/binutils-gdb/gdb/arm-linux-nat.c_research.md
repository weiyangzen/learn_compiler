# Research: sources/binutils-gdb/gdb/arm-linux-nat.c

Source group: `group-000281-e1bda254c644`
Grouped report: `Docs/researches/groups/group-000281-e1bda254c644_research.md`

## `sources/binutils-gdb/gdb/arm-linux-nat.c`
- Purpose: Linux/ARM native backend for ptrace register transfer, target-description detection, TLS support for `libthread_db`, and hardware breakpoint/watchpoint management.
- Important symbols: `arm_linux_nat_target`, the register helpers `fetch_regs/fpregs/wmmx_regs/vfp_regs` and `store_*`, `ps_get_thread_area`, `read_description`, hardware-breakpoint capability/state structs, and the per-thread/process caches used by `low_*` hooks.
- Dependencies/integration: depends on Linux ptrace interfaces, `linux_nat_target`, ARM/Linux tdep helpers, AArch32 regcache helpers, auxv/HWCAP detection, and thread/LWP management. It is the runtime/native half paired with `arm-linux-tdep.c`.
- Risks/study notes: hardware breakpoint capability is cached in a static singleton from the first successful probe, which can become a hidden assumption if multiple inferiors or environments differ. The watchpoint path enforces kernel interface limits (power-of-two lengths, bounded by `max_wp_length`) and includes a specific workaround for `PTRACE_SETHBPREGS` address/control validation ordering.
