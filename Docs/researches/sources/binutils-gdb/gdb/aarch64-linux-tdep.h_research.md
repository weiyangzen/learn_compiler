# Research: sources/binutils-gdb/gdb/aarch64-linux-tdep.h

Source group: `group-000273-6b469ffa4839`
Grouped report: `Docs/researches/groups/group-000273-6b469ffa4839_research.md`

## `sources/binutils-gdb/gdb/aarch64-linux-tdep.h`
Purpose: tiny header exposing Linux AArch64 regset sizes and exported regset descriptors.

Important symbols/configuration:
- `AARCH64_LINUX_SIZEOF_GREGSET` = 34 x-register-sized slots: X0-X30, SP, PC, PSTATE.
- `AARCH64_LINUX_SIZEOF_FPREGSET` = 33 vector-sized slots: V0-V31 plus FPCR/FPSR packed into a padded layout.
- Declares `aarch64_linux_gregset` and `aarch64_linux_fpregset`.

Dependencies:
- Uses `regset.h` and register-size macros from the broader AArch64 target headers.

Integration role:
- Shared contract between Linux AArch64 regset producers/consumers, especially native/corefile code.

Risks:
- These size macros encode Linux ABI layout assumptions. If kernel/user note layouts change, users of these constants will silently mis-size transfers.

Study notes:
- This header is only the public surface; the real behavior lives in `aarch64-linux-tdep.c`.
