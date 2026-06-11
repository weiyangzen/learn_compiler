# Research: sources/binutils-gdb/gdbsupport/x86-xstate.h

Source group: `group-000416-b69360b4b02d`
Grouped report: `Docs/researches/groups/group-000416-b69360b4b02d_research.md`

## `sources/binutils-gdb/gdbsupport/x86-xstate.h`
- Purpose: shared x86 XSAVE layout/constants header for register-state handling and coredump interpretation.
- Important symbols/config: feature ID/bit macros for x87/SSE/AVX/AVX512/PKRU/CET_U; mask macros such as `X86_XSTATE_ALL_MASK`; `x86_xsave_layout` with offsets for AVX/K/ZMM/PKRU regions and `constexpr` equality operators; size and predicate macros like `X86_XSTATE_AVX_SIZE`, `HAS_AVX`, `HAS_PKRU`.
- Integration role: centralizes the bitmap and layout contract used when decoding XSAVE areas and the Linux `NT_X86_XSTATE` note, including `I386_LINUX_XSAVE_XCR0_OFFSET`.
- Risks/study notes: this is ABI-adjacent data layout code, so wrong constants or offset assumptions would corrupt register decoding; offsets of `0` explicitly mean a feature/register block is absent.
