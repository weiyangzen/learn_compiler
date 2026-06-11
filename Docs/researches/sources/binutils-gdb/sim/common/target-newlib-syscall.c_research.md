# Research: sources/binutils-gdb/sim/common/target-newlib-syscall.c

Source group: `group-000602-397a5e69c891`
Grouped report: `Docs/researches/groups/group-000602-397a5e69c891_research.md`

## `sources/binutils-gdb/sim/common/target-newlib-syscall.c`
- Purpose: defines target-specific syscall-number maps for multiple newlib/libgloss ABIs (`cr16`, `d10v`, `mcore`, `riscv`, `sh`, `v850`, and a generic init map).
- Important symbols: each `cb_*_syscall_map[]` table maps a `CB_SYS_*` enum to a target syscall number macro from `target-newlib-syscall.h`; the RISC-V table is notably broader and includes Linux-like calls such as `openat`, `mmap`, `clock_gettime64`, `writev`.
- Dependencies: `sim/callback.h` plus the generated macro definitions in `target-newlib-syscall.h`.
- Integration role: this data drives `cb_target_to_host_syscall`/related translation so generic syscall execution in `syscall.c` can interpret trap numbers from different target ABIs.
- Risks: tables are generator-owned; if the corresponding callback dispatcher lacks support for listed `CB_SYS_*` operations, translation succeeds but execution may still end in `ENOSYS`; ABI numbers are target-contract data and must stay synchronized with newlib/libgloss.
- Study notes: there is visible heterogeneity across targets, from legacy small syscall sets to the much richer RISC-V map, which suggests simulator ports may share dispatcher code but expose very different guest ABIs.
