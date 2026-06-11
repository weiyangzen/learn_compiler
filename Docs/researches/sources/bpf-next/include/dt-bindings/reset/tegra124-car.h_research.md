# Research: sources/bpf-next/include/dt-bindings/reset/tegra124-car.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/reset/tegra124-car.h`
Tiny Tegra124 CAR reset binding exposing a computed namespace via `TEGRA124_RESET(x)`. Only `TEGRA124_RST_DFLL_DVCO` is defined here, meaning the binding piggybacks on a shared CAR numbering scheme where this block lives at bank `6 * 32`. Risk: consumers must preserve the arithmetic form because the encoded value is part of the binding ABI.
