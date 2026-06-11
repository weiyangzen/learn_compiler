# Research: sources/binutils-gdb/ld/testsuite/ld-riscv-elf/tls.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/tls.s`
Purpose: comprehensive RISC-V TLS relocation exerciser covering GD, IE, and TLSDESC-style sequences for both global `sg1` and local `sl1` TLS variables in `.tbss`. Important symbols/config: `.section .tbss,"awT",@nobits`, `__tls_get_addr` call sites, `%tlsdesc_*` relocations at `.desc1`/`.desc2`, and use of `tp` for IE address formation. Dependencies: assembler TLS pseudos, linker TLS relaxation/conversion, and a helper definition of `__tls_get_addr`. Risk/study note: this file is all about relocation encodings and visibility/locality effects; the dummy runtime behavior is irrelevant.
