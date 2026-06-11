# Research: sources/bpf-next/arch/powerpc/include/asm/sfp-machine.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/sfp-machine.h`
- Machine-specific glue for the software floating-point emulator on 32-bit PPC.
- It defines fundamental word types, multiply/divide “meat” macros, NaN encodings, exception-bit mappings to FPSCR/SPEFSCR, rounding-mode extraction, pack/unpack helpers, and big integer helpers like `add_ssaaaa`, `sub_ddmmss`, `umul_ppmm`, and `udiv_qrnnd`.
- Dependencies include current task state (`current->thread.fp_state.fpscr` or `spefscr`), kernel scheduler headers, byte order, and the generic soft-fp framework that consumes these macros.
- Risks/study notes: this header is highly ABI- and codegen-sensitive; many macros assume exact FPSCR bit positions and current-thread state layout, and it has separate SPE vs classic-FPU behavior that materially changes exception handling.
