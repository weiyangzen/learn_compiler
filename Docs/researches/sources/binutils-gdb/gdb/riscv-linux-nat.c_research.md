# Research: sources/binutils-gdb/gdb/riscv-linux-nat.c

Source group: `group-000348-6c35ba7bdb22`
Grouped report: `Docs/researches/groups/group-000348-6c35ba7bdb22_research.md`

## `sources/binutils-gdb/gdb/riscv-linux-nat.c`
- Purpose: GNU/Linux native RISC-V target implementation for register access and target-description discovery.
- Important symbols: `riscv_linux_nat_target` overrides `fetch_registers`, `store_registers`, and `read_description`; `supply_gregset_regnum` / `fill_gregset` map Linux kernel GPR layout to GDB’s numbering (kernel stores PC in slot 0, GDB in `RISCV_PC_REGNUM`); `supply_fpregset_regnum` / `fill_fpregset` do the same for FP registers and `FCSR`; `read_description` calls `riscv_linux_read_features` then `riscv_lookup_target_description`.
- Dependencies/configuration: uses `ptrace(PTRACE_GETREGSET/SETREGSET)` with `NT_PRSTATUS` and `NT_FPREGSET`, `struct iovec`, Linux nat base classes, ELF greg/fpreg types, and `nat/riscv-linux-tdesc.h`. `NFPREG` is locally defined as a workaround for glibc header issues.
- Integration role: this is the live-process Linux backend underneath RISC-V GDB sessions; it fills the register cache and chooses an architecture description matching the inferior’s actual feature set.
- Risks/study notes: only integer regs, FP regs, and `MISA` are handled; `MISA` is currently faked as zero and other CSRs are intentionally unsupported for security reasons. FP transfer size depends on runtime `register_size`, so target description and kernel regset sizing must stay consistent.
