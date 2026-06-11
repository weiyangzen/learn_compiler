# Research: sources/bpf-next/tools/perf/arch/common.c

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/common.c`
**Purpose:** Cross-arch helper code for locating binutils and answering one architecture property. **Key symbols/config:** triplet lists for `arc/arm/arm64/powerpc/riscv32/riscv64/s390/sh/sparc/x86/mips`; `lookup_path()` scans `PATH`; `perf_env__lookup_binutils_path()` prefers native tool, then `CROSS_COMPILE`, then known triplets; `perf_env__lookup_objdump()` is the public wrapper; `perf_env__single_address_space()` returns false only for `"sparc"` because it directly returns `strcmp(...)`. **Dependencies/integration:** uses `perf_env__arch()`, `ui__error()`, `scnprintf()`, `zfree()`, and environment variables. **Risks/study notes:** exact arch-string matching is brittle; only `objdump` is exposed here; `single_address_space()` depends on C truthiness and is easy to misread because nonzero means true for all non-sparc arches.
