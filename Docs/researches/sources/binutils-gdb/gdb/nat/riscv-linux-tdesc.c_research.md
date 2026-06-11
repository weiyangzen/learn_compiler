# Research: sources/binutils-gdb/gdb/nat/riscv-linux-tdesc.c

Source group: `group-000334-ff4997df12fa`
Grouped report: `Docs/researches/groups/group-000334-ff4997df12fa_research.md`

## `sources/binutils-gdb/gdb/nat/riscv-linux-tdesc.c`
Purpose: detect RISC-V Linux native architectural features for target-description selection. Important symbols: `riscv_linux_read_features` sets `xlen` from `sizeof (elf_greg_t)` and probes `flen` by repeatedly attempting `PTRACE_GETREGSET` on `NT_FPREGSET` with larger slot widths; `NFPREG` is defined locally to work around glibc header issues. Integration: returns a `riscv_gdbarch_features` struct consumed by RISC-V tdesc/gdbarch code. Risks/study notes: `flen` probing depends on regset layout and `EINVAL`/`EIO` meanings; only powers-of-two slot sizes are considered; unexpected ptrace errors become fatal via `perror_with_name`.
