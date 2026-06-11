# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtmips.h

Source group: `group-003010-a1f28c6d539e`
Grouped report: `Docs/researches/groups/group-003010-a1f28c6d539e_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtmips.h`
- Purpose: private declarations/macros shared by the MTMIPS generic driver and the SoC-specific Ralink/Mediatek MIPS pinmux tables.
- Important symbols: `FUNC`, `GRP`, `GRP_G`, `struct mtmips_pmx_func`, `struct mtmips_pmx_group`, `mtmips_pinctrl_init()`.
- Dependencies: relies on kernel types/macros such as `ARRAY_SIZE`, `u32`, and `struct platform_device` supplied indirectly by including C files.
- Integration role: this is the table-definition ABI. SoC drivers build static arrays of `mtmips_pmx_func` and `mtmips_pmx_group` with these macros, then pass them into `mtmips_pinctrl_init()`.
- Risks: `value`, `mask`, and `gpio` are `char`, so the design assumes small mux values/masks. That is fine for the visible SoCs but can become a silent limitation for wider fields. The header also does not use `const` on several pointers, so table data becomes writable at runtime.
- Study notes: `GRP()` encodes “GPIO value equals mask,” while `GRP_G()` lets a caller override the GPIO encoding separately. That distinction matters for groups where GPIO is not represented by all-zero/all-one in the mux field.
