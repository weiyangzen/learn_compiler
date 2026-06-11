# Research: sources/bpf-next/drivers/clk/samsung/clk-exynos-arm64.h

Source group: `group-001171-1d66f7c1f4eb`
Grouped report: `Docs/researches/groups/group-001171-1d66f7c1f4eb_research.md`

## `sources/bpf-next/drivers/clk/samsung/clk-exynos-arm64.h`
- Purpose: public declarations for the shared arm64 Exynos CMU helpers in `clk-exynos-arm64.c`.
- Exposed API: `exynos_arm64_register_cmu()`, `exynos_arm64_register_cmu_pm()`, `exynos_arm64_cmu_suspend()`, and `exynos_arm64_cmu_resume()`.
- Dependency surface: includes `clk.h`, so callers are expected to build `struct samsung_cmu_info` instances from Samsung clock framework types.
- Integration role: this is the bridge header used by SoC CMU files such as the ARTPEC drivers to pick either early registration or PM-aware platform-driver registration.
- Study note: the header is intentionally thin; all behavior and policy live in the `.c` file.
