# Research: sources/bpf-next/drivers/clk/qcom/Makefile

Source group: `group-001118-e450781be68e`
Grouped report: `Docs/researches/groups/group-001118-e450781be68e_research.md`

## `sources/bpf-next/drivers/clk/qcom/Makefile`
Purpose: maps Qualcomm clock Kconfig symbols to object files and assembles the shared `clk-qcom.o` support library.

Important symbols/configuration:
- Core library:
  - `obj-$(CONFIG_COMMON_CLK_QCOM) += clk-qcom.o`
  - `clk-qcom-y` aggregates shared primitives: `common.o`, `clk-regmap.o`, PLL/RCG/branch helpers, reset and optional `gdsc.o`.
- Feature-gated shared pieces:
  - `clk-qcom-$(CONFIG_KRAIT_CLOCKS) += clk-krait.o`
  - `clk-qcom-$(CONFIG_QCOM_GDSC) += gdsc.o`
- Per-driver build rules are keyed directly from the Kconfig symbols.

Dependencies/integration:
- This file is the concrete build realization of `Kconfig`.
- SoC drivers rely on the shared `clk-qcom.o` helper library compiled when `COMMON_CLK_QCOM` is enabled.
- Several configs build multiple translation units together (for example APCS MSM8996, Kaanapali CAM BIST, SA8775P dual DISPCC).

Risks:
- The comment says “Keep alphabetically sorted by config”, but additions need careful review because multi-object lines make ordering drift easy.
- There are suspicious object list entries:
  - `obj-$(CONFIG_CLK_GLYMUR_GPUCC) += gpucc-glymur.o gxclkctl-kaanapali.o`
  - `obj-$(CONFIG_CLK_KAANAPALI_GPUCC) += gpucc-kaanapali.o gxclkctl-kaanapali.o`
  - `obj-$(CONFIG_SM_GPUCC_8750) += gpucc-sm8750.o gxclkctl-kaanapali.o`
  These reuse `gxclkctl-kaanapali.o` across unrelated configs and may be intentional shared code, but it is a build-coupling hotspot.
- The Makefile must stay synchronized with `Kconfig`; missing or extra object mappings silently break coverage.

Study notes:
- Read this alongside `Kconfig` to understand which C files are root providers versus shared helpers.
- Multi-object entries often indicate split controllers or shared sub-block implementations.
