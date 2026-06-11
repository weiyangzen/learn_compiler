# Research: sources/bpf-next/arch/sparc/include/asm/mmu_64.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/mmu_64.h`
- Purpose: sparc64 MMU context/TSB metadata and context-bit encoding.
- Key symbols/config: context width/masks (`CTX_*`), TSB entry alignment, `struct tsb`, `struct tsb_config`, TSB indices (`MM_TSB_BASE/HUGE`), ADI tag-storage descriptor, and `mm_context_t` containing TSB config, `hv_tsb_descr[]`, `adi`, and tag storage.
- Dependencies/integration: includes `asm/hypervisor.h`; low-level MMU setup, TSB management, ADI, and context switching all depend on these ABI-stable fields.
- Risks/study notes: `CTX_VALID()` compares version bits against `tlb_context_cache`, so contexts are versioned rather than simply numbered; `mm_context_t` is large and lock-bearing, not a scalar token.
