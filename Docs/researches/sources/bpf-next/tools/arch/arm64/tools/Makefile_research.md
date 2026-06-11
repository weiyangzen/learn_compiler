# Research: sources/bpf-next/tools/arch/arm64/tools/Makefile

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/arm64/tools/Makefile`
- Purpose: generates the arm64 tools header `asm/sysreg-defs.h` from an AWK script and a sysreg table.
- Important symbols and deps: `arm64_gen_sysreg`, `arm64_sysreg_tbl`, `arm64_generated_dir`, `arm64_sysreg_defs`; includes `tools/scripts/Makefile.include`.
- Integration/risk/study notes: build-time generation is part of the contract for [`asm/sysreg.h`](sources/bpf-next/tools/arch/arm64/include/asm/sysreg.h). Risk is stale generated output or broken relative-path computation if `top_srcdir`/`OUTPUT` handling changes.
