# Research: sources/bpf-next/arch/arm/mach-rockchip/pm.h

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-rockchip/pm.h`
Exports bootdata symbols consumed by the RK3288 resume assembly and defines PMU/SGRF register offsets plus power-mode bit enums. This header is the cross-language register contract for suspend/resume and must stay aligned with `pm.c` and `sleep.S`.
