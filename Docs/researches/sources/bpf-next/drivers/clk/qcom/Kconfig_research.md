# Research: sources/bpf-next/drivers/clk/qcom/Kconfig

Source group: `group-001118-e450781be68e`
Grouped report: `Docs/researches/groups/group-001118-e450781be68e_research.md`

## `sources/bpf-next/drivers/clk/qcom/Kconfig`
Purpose: Kconfig surface for Qualcomm clock support, defining the umbrella `COMMON_CLK_QCOM` option plus a very large set of SoC/subsystem-specific clock controller drivers.

Important symbols/configuration:
- Base booleans:
  - `KRAIT_CLOCKS` selects `KRAIT_L2_ACCESSORS`
  - `QCOM_GDSC` selects `PM_GENERIC_DOMAINS if PM`
- Top-level menu:
  - `COMMON_CLK_QCOM` depends on `OF` and `ARCH_QCOM || COMPILE_TEST`
  - Selects shared infrastructure: `RATIONAL`, `REGMAP_MMIO`, `RESET_CONTROLLER`, `INTERCONNECT`, `INTERCONNECT_CLK`
- Per-driver configs follow common patterns:
  - Global clock controllers (`*_GCC`)
  - Display/camera/video/GPU/TCSR/LPASS/APCS/APSS/IPQ/NSSCC families
  - PLL-only blocks (`QCOM_A53PLL`, `QCOM_A7PLL`, `IPQ_APSS_PLL`, `QCOM_HFPLL`)

Dependencies/integration:
- This file is the build-time entry point feeding the companion `drivers/clk/qcom/Makefile`.
- Many subsystem drivers depend on their matching GCC symbol (`select CLK_*_GCC` or `depends on *_GCC`), enforcing registration order at config time.
- `QCOM_GDSC` is repeatedly selected where power domains are exposed alongside clocks.

Risks:
- This file mixes `select` and `depends on` heavily; changes must preserve bootstrapping relationships or drivers may compile without required root clocks.
- There are formatting inconsistencies (for example `IPQ_NSSCC_9574` indentation, some help text alignment) that make maintenance noisier.
- There is an apparent duplicate symbol definition for `SM_VIDEOCC_8450` near the end of the file; duplicate config blocks are easy to desynchronize.

Study notes:
- The organization is SoC-family driven, not subsystem-library driven.
- New clock drivers typically need both a `config` here and a matching `obj-$(CONFIG_...)` entry in the Makefile.
