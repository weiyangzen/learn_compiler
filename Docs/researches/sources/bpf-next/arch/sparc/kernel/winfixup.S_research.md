# Research: sources/bpf-next/arch/sparc/kernel/winfixup.S

Source group: `group-000893-ec053a4a6885`
Grouped report: `Docs/researches/groups/group-000893-ec053a4a6885_research.md`

## `sources/bpf-next/arch/sparc/kernel/winfixup.S`
- Purpose: sparc64 fixup handlers for invalid user stack pointers during window spill/fill, including misaligned (`mna`) and data-access (`dax`) variants.
- Important symbols/config: `spill_fixup*`, `fill_fixup*`, `winfix_mna`, `winfix_dax`, thread-info fields like `TI_WSAVED`, `TI_RWIN_SPTRS`, `TI_REG_WINDOW`, and fault-code synthesis.
- Dependencies/integration: interacts with `do_sparc64_fault()`, `mem_address_unaligned()`, `{sun4v,spitfire}_data_access_exception()`, and trap-return code.
- Risks/study notes: it manually serializes 32-bit vs 64-bit register windows and rewrites `%cwp/%tnpc`. Any offset drift between assembly constants and C structs would be catastrophic here.
