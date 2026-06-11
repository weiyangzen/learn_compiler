# Research: sources/binutils-gdb/gdbserver/linux-or1k-low.cc

Source group: `group-000408-15fd13277b37`
Grouped report: `Docs/researches/groups/group-000408-15fd13277b37_research.md`

## `sources/binutils-gdb/gdbserver/linux-or1k-low.cc`
- Purpose: Minimal OpenRISC Linux backend for `gdbserver`: target description setup, general register regset handling, software breakpoints, PC access, and TLS lookup.
- Important symbols/config:
  - `or1k_target` only implements the basic Linux hooks needed for register transfer and breakpoints.
  - `or1k_num_regs = 35`; `or1k_regmap` marks PC/orig-r11/syscall-no as unavailable through `PTRACE_PEEKUSER`-style access.
  - `or1k_breakpoint = 0x21000001` defines the trap instruction used for software breakpoints.
  - Single regset entry uses `PTRACE_GETREGSET`/`SETREGSET` with `NT_PRSTATUS`.
- Dependencies/integration:
  - Uses `linux-low.h`, `nat/gdb_ptrace.h`, `<asm/ptrace.h>`, `elf/common.h`, and `gdb_proc_service.h`.
  - Depends on auto-generated `tdesc_or1k_linux`.
- Integration role:
  - Exposes one `regs_info` with one general regset and a simple `usrregs` map.
  - `initialize_low_arch` initializes the target description and regset info; `the_linux_target` registers the backend.
- Risks/study notes:
  - No custom fetch/store fallback logic beyond the unavailable-register mask; this backend assumes kernel regset support is correct.
  - PC is handled outside `or1k_regmap` via generic `linux_get_pc_32bit`/`linux_set_pc_32bit`.
  - Good “small architecture backend” example: single regset, fixed-width registers, no watchpoint or tracepoint machinery.
