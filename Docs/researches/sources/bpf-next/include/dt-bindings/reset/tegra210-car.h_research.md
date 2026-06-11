# Research: sources/bpf-next/include/dt-bindings/reset/tegra210-car.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/reset/tegra210-car.h`
Minimal Tegra210 CAR reset binding using `TEGRA210_RESET(x)` to encode a reset-bank offset. Exposes `TEGRA210_RST_DFLL_DVCO` and `TEGRA210_RST_ADSP`, so this file is a narrow extension to a larger CAR reset space. Risk is low, but the arithmetic macro is part of the stable value definition.
