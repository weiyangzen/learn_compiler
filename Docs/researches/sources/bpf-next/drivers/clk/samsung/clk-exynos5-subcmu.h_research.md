# Research: sources/bpf-next/drivers/clk/samsung/clk-exynos5-subcmu.h

Source group: `group-001173-67bc924955f3`
Grouped report: `Docs/researches/groups/group-001173-67bc924955f3_research.md`

## `sources/bpf-next/drivers/clk/samsung/clk-exynos5-subcmu.h`
Purpose: small public interface for Exynos5 sub-CMU support.

Important symbols/configuration:
- `struct exynos5_subcmu_reg_dump` stores register offset, forced suspend value, bitmask, and saved masked value.
- `struct exynos5_subcmu_info` describes each sub-CMU’s divider/gate tables, suspend register list, and power-domain label.
- `exynos5_subcmus_init()` is the only exported entry point.

Dependencies:
- Requires Samsung clock structure types (`samsung_div_clock`, `samsung_gate_clock`, `samsung_clk_provider`) from included users.

Integration role:
- Main Exynos5 clock drivers construct static `exynos5_subcmu_info` objects and pass them into `exynos5_subcmus_init()`.
- `clk-exynos5-subcmu.c` consumes these descriptors to build domain-local clock providers.

Risks:
- `pd_name` is plain text and must match DT `label`.
- The suspend format only supports masked save/restore, so more complex sequencing would need extra logic elsewhere.

Study notes:
- This header is intentionally narrow; almost all behavior lives in the `.c` helper and SoC-specific static data.
