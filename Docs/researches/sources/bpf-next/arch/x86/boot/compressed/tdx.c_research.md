# Research: sources/bpf-next/arch/x86/boot/compressed/tdx.c

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/compressed/tdx.c`
Early TDX guest detection and I/O redirection: `early_tdx_detect()` checks the TDX CPUID signature and, if present, swaps `pio_ops` over to TDX hypercall-backed `inb/outb/outw` helpers. It depends on `cpuid_count()`, shared TDX ABI structs, and the indirection layer in `io.h`; the key risk is that once detected, even basic port I/O semantics depend on successful `TDVMCALL`.
