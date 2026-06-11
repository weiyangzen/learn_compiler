# Research: sources/binutils-gdb/gdb/arch/ppc-linux-common.c

Source group: `group-000281-e1bda254c644`
Grouped report: `Docs/researches/groups/group-000281-e1bda254c644_research.md`

## `sources/binutils-gdb/gdb/arch/ppc-linux-common.c`
- Purpose: common Linux/PPC feature detection and target-description selection logic.
- Important symbols: `ppc_linux_has_isa205` uses `PPC_FEATURE_HAS_DFP` as a proxy for ISA 2.05-era enlarged FPSCR; `ppc_linux_match_description` selects one prebuilt `target_desc` from feature booleans like `vsx`, `altivec`, `isa205`, `isa207`, `htm`, `ppr_dscr`.
- Dependencies/integration: depends on `ppc-linux-common.h` and `ppc-linux-tdesc.h`, which declares the static generated descriptions. This is the central switchboard that maps runtime-detected PPC features to a concrete tdesc.
- Risks/study notes: the ISA 2.05 test is intentionally heuristic because HWCAP reporting is inconsistent. If future kernels or CPUs decouple higher-FPSCR behavior from DFP, this proxy could misclassify targets.
