# Research: sources/bpf-next/lib/raid6/test/Makefile

Source group: `group-003981-4eead9a23caf`
Grouped report: `Docs/researches/groups/group-003981-4eead9a23caf_research.md`

## `sources/bpf-next/lib/raid6/test/Makefile`
- Purpose: userspace build harness for RAID-6 library/test code across multiple SIMD backends.
- Important configuration: auto-detects `ARCH` from `uname -m`; conditionally sets `CONFIG_X86_32`, `CONFIG_X86_64`, `CONFIG_RISCV`, `CONFIG_LOONGARCH`, `CONFIG_ALTIVEC`, `CONFIG_KERNEL_MODE_NEON`, `CONFIG_RISCV_ISA_V`, and CPU feature defines for LSX/LASX.
- Dependencies: compiles copied source files from `..`, generated unrolled `.c` files via `unroll.awk`, and generated `tables.c` via `mktables`.
- Integration role: builds `raid6.a` and the `raid6test` executable, selecting architecture-specific objects much like the kernel Kbuild would.
- Risks: feature probing uses ad hoc compile tests and `rm ./-.o`; portability is limited and assumptions about toolchain names/options are hard-coded (`gcc`, `ld`, `ar`).
- Study notes: the copy rules (`%.c: ../%.c`) mean the test directory uses local snapshots of source files; generated unroll variants correspond directly to `.uc` templates.
