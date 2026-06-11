# Research: sources/binutils-gdb/gdb/riscv-fbsd-tdep.h

Source group: `group-000348-6c35ba7bdb22`
Grouped report: `Docs/researches/groups/group-000348-6c35ba7bdb22_research.md`

## `sources/binutils-gdb/gdb/riscv-fbsd-tdep.h`
- Purpose: small shared header for FreeBSD/RISC-V regset constants and extern regset objects.
- Important symbols/configuration: `RISCV_FBSD_NUM_GREGS` defines the GPR block as 31 X registers plus `EPC` and `SSTATUS`; `RISCV_FBSD_SIZEOF_FPREGSET` fixes FP core/native storage at 32 × 128-bit FP regs plus 64-bit `CSR_FCSR`, regardless of narrower ISA support; exports `riscv_fbsd_gregset` and `riscv_fbsd_fpregset`.
- Dependencies: includes `regset.h` only; consumers are the native and tdep implementations.
- Integration role: centralizes the FreeBSD register-set ABI so native ptrace code and corefile/tdep code stay in sync.
- Risks/study notes: the FP regset size is intentionally maximal even when only `F` or `D` is supported; any producer/consumer mismatch on this fixed-size assumption will corrupt FP register interpretation.
