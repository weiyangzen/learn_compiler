# Research: sources/bpf-next/arch/sparc/include/asm/sigcontext.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/sigcontext.h`
Purpose: signal-frame ABI definitions across old SunOS-style, 32-bit, and sparc64 signal contexts. It defines `sigcontext32`, compact `__siginfo32_t`, register-window save structures, sparc64 FPU save blocks, and the full sparc64 `struct sigcontext` including embedded siginfo storage, altstack state, masks, and optional FPU/rwindow save pointers. Integration is with signal delivery/restoration and compat ABI handling; risk is high ABI sensitivity, especially around register-window saves and pointer-sized fields.
