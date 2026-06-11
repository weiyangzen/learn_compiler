# Research: sources/bpf-next/arch/mips/include/asm/mips-gic.h

Source group: `group-000775-5f25c565feac`
Grouped report: `Docs/researches/groups/group-000775-5f25c565feac_research.md`

## `sources/bpf-next/arch/mips/include/asm/mips-gic.h`
Purpose: Global Interrupt Controller register API atop the CPS accessor model. It defines shared/local/redirect/user offsets, a large set of accessor macros for whole registers, per-interrupt registers, and bit-per-interrupt state, plus GIC config/route/compare/local-interrupt definitions and helper APIs like `mips_gic_present()` and `mips_gic_vx_map_reg()`; dependencies are `mips-cps.h`, raw IO, and `mips_cm_is64`. Integration is interrupt routing, masking, polarity/trigger programming, and timer/perf/FDC interrupt lookup on GIC systems; visible risk is macro complexity, and the `GIC_VX_ACCESSOR_*_INTR_BIT` definitions appear arity-inconsistent with `GIC_ACCESSOR_*_INTR_BIT`, which is worth verifying before use.
