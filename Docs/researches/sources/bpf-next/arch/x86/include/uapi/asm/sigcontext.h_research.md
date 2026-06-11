# Research: sources/bpf-next/arch/x86/include/uapi/asm/sigcontext.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/sigcontext.h`
Purpose: comprehensive x86 signal-context ABI, including 32/64-bit sigcontext, legacy/new fpstate layouts, xstate extension markers, and user-visible compatibility aliases. Important symbols: `FP_XSTATE_MAGIC1/2`, `struct _fpstate_{32,64}`, `struct _xstate`, `struct sigcontext_{32,64}`, userland `struct sigcontext`. Dependencies/integration: central to signal delivery/return, core dumps, debuggers, and libc unwinding. Risks/study notes: highly compatibility-sensitive, with comments documenting historical quirks and how extended xstate is discovered in-band.
