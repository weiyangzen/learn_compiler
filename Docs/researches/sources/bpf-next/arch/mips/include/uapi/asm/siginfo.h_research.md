# Research: sources/bpf-next/arch/mips/include/uapi/asm/siginfo.h

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/siginfo.h`
- Purpose: MIPS UAPI override layer for signal info ABI, layered on `asm-generic/siginfo.h`.
- Important symbols: `__ARCH_SIGEV_PREAMBLE_SIZE`, `__ARCH_HAS_SWAPPED_SIGINFO`, and IRIX-compatible redefinitions of `SI_ASYNCIO`, `SI_TIMER`, `SI_MESGQ`.
- Dependencies/integration: depends on generic siginfo layout, but changes user-visible `si_code` values for MIPS userland compatibility.
- Risks/study notes: these constants are ABI surface; changing values would break userspace expecting MIPS/IRIX numbering.
