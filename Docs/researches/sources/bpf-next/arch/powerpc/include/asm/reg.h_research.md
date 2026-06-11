# Research: sources/bpf-next/arch/powerpc/include/asm/reg.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/reg.h`
- Master PowerPC register header for kernel code. It centralizes MSR bit positions/masks, SPR numbers, exception/status bitfields, transactional-memory helpers, PVR IDs, and inline asm accessors like `mfmsr()`, `mtmsr()`, `mfspr()`, `mtspr()`, and `wrtee()`.
- Configuration gates shape the ABI surface: `CONFIG_BOOKE` pulls in `reg_booke.h`, `CONFIG_FSL_EMB_PERFMON` adds `reg_fsl_emb.h`, `CONFIG_PPC64`/`CONFIG_PPC_BOOK3S_64`/`CONFIG_PPC_BOOK3E_64` choose 64-bit MSR semantics and SPRG/PACA access patterns, and `CONFIG_PPC_TRANSACTIONAL_MEM` enables `MSR_TM_ACTIVE()`.
- Integration role is foundational: trap code, MMU/page-fault logic, perf, idle/power management, KVM/hypervisor paths, context switching, and asm all consume these constants/macros; `GET_PACA`/`SET_PACA` and scratch-register macros are especially architecture glue.
- Risks/study notes: many names alias the same bit or SPR depending on CPU family (`MSR_POW`/`MSR_WE`, `SPRN_PIR`, BookE conflicts), so consumers must match the right config path; `__MASK()` width differs for assembler vs C; several semantics depend on endian and privilege mode, and the inline asm helpers are memory-order relevant.
