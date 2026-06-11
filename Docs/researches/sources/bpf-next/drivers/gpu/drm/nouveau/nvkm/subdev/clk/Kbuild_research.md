# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/clk/Kbuild

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/clk/Kbuild`
Purpose: build manifest for the clock subdevice family. Important configuration: includes generic plus many generation-specific clock backends and PLL helpers, with `gk20a_devfreq.o` conditional on `CONFIG_PM_DEVFREQ`. Integration role: shows clock support spans classic desktop GPUs and Tegra-style SoCs; useful for locating future clock consumers of BIOS PLL/perf parsers.
