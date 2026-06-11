# Research: sources/bpf-next/arch/sh/kernel/vsyscall/Makefile

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/kernel/vsyscall/Makefile`
- Purpose: builds the SH vDSO/vsyscall image, symbol mirror object, and embedded binary blobs.
- Important symbols/config: `vsyscall-trapa.so` is linked with a special linker script; `vsyscall-dummy.o` is a relocatable mirror of DSO layout; `vsyscall-syms.o` uses `ld -R` to expose DSO symbols to kernel code.
- Dependencies/integration: feeds `vsyscall-syscall.S` `.incbin` and `vsyscall.c` symbol boundaries; uses Kbuild target registration and exported `CPPFLAGS_vsyscall.lds`.
- Risks/study notes: build is highly layout-sensitive; symbol parity between `.so` and dummy relocatable object is essential for kernel-side references.
