# Research: sources/bpf-next/drivers/media/platform/rockchip/Makefile

Source group: `group-002205-5f6a8d1c40e7`
Grouped report: `Docs/researches/groups/group-002205-5f6a8d1c40e7_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/Makefile`
Top-level Rockchip media makefile selecting the four child directories unconditionally under `obj-y`. This is pure build wiring; it matters because per-driver `CONFIG_` gating is deferred to each child directory’s own `Makefile`.
