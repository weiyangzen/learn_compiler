# Research: sources/bpf-next/arch/powerpc/math-emu/math_efp.c

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/math-emu/math_efp.c`
SPE/e500 floating-point emulation and rounding-fixup path. `do_spe_mathemu()` decodes SPE instructions, unpacks scalar/vector single or double values from `evr`/GPR state, performs soft-fp operations, updates `SPEFSCR` and CR fields, and handles software exception mode; `speround_handler()` patches up round-to-±inf cases; `spe_mathemu_init()` detects the e500 a005 erratum. Dependencies are heavy: SPE register ABI, `soft-fp`, per-thread `evr`/`spefscr_last`, `PR_FP_EXC_*`, and PVR detection. Risks are high because this is ISA- and CPU-erratum-sensitive, with many opcode-specific semantic branches and manual exception-bit reconciliation.
