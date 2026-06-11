# Research: sources/bpf-next/arch/powerpc/platforms/pseries/Kconfig

Source group: `group-000849-c2efef339f51`
Grouped report: `Docs/researches/groups/group-000849-c2efef339f51_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/Kconfig`
- Purpose: configuration surface for pSeries platform support and major subfeatures: SPLPAR, DTL, energy, IO event IRQs, LPARCFG, shared-memory LPAR, CMM, HTM dump, hypervisor PMUs, IBMVIO/IBMEBUS, PKS, PAPR SCM, and secure VM.
- Important symbols/config: `PPC_PSERIES` selects a large base feature set including RTAS, XICS/XIVE, SMP, SWIOTLB, and PCI/MSI infrastructure. Many follow-on options default `y` or `m`, so pSeries builds pull in substantial platform code by default.
- Dependencies/integration: controls compilation of files in `platforms/pseries/Makefile`; flags like `PPC_PSERIES_DEBUG`, `CMM`, `HTMDUMP`, `IO_EVENT_IRQ`, and `PPC_SVM` directly gate code paths seen in this subset.
- Risks/study notes: several symbols are internal/no-prompt plumbing (`PARAVIRT*`, `IBMVIO`, `PSERIES_PLPKS`). Help text indicates runtime behavior assumptions, especially SPLPAR/shared-memory LPAR and SVM.
