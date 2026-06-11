# Research: sources/bpf-next/arch/mips/include/asm/mach-loongson2ef/cs5536/cs5536_mfgpt.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-loongson2ef/cs5536/cs5536_mfgpt.h`
Purpose: CS5536 MFGPT timer support declarations and constants. It conditionally exposes setup/enable/disable functions, defines `MFGPT_TICK_RATE`, `COMPARE`, and register offsets based on `mfgpt_base`, integrating timekeeping/clocksource code with the southbridge timer. Risks/study: the `COMPARE` calculation ties directly to `HZ`, so timing precision depends on that build-time constant.
