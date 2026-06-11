# Research: sources/bpf-next/arch/um/kernel/skas/Makefile

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/kernel/skas/Makefile`
Purpose: build rules for skas kernel objects and the embedded userspace stub executable. Important configuration: `obj-y` includes `stub.o`, `mmu.o`, `process.o`, `syscall.o`, `uaccess.o`, `stub_exe_embed.o`; `STUB_EXE_LDFLAGS = -Wl,-n -static`; `CFLAGS_NO_HARDENING` for `stub.o` and `stub_exe.o`; `KCOV_INSTRUMENT := n`. Dependencies: Kbuild custom rules from `arch/um/scripts/Makefile.rules`, objcopy step producing stripped `stub_exe`, and assembly embed of the final ELF. Integration role: turns `stub_exe.c` into a standalone static helper binary and embeds it back into the UML kernel image. Risks/study notes: the stub is intentionally built without some hardening/profiling features because register/positioning constraints matter; clang auto-var-init is explicitly disabled to avoid unwanted `memset()` calls.
