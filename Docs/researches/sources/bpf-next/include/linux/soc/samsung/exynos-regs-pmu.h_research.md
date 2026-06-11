# Research: sources/bpf-next/include/linux/soc/samsung/exynos-regs-pmu.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/samsung/exynos-regs-pmu.h`
- Purpose: extremely large register-definition header for Samsung/Exynos PMU blocks across many SoCs, plus Tensor GS101 and ExynosAuto variants.
- Important symbols: hundreds of register offsets and option/status bits spanning central sequencing, wakeup, PHY control, per-core/per-domain power registers, retention/isolation, reset, clock-stop/sysclk, and SoC-specific additions.
- Dependencies/integration: this is the shared source of truth for low-level PMU drivers, suspend/resume code, CPU hotplug, PHY power control, and wakeup handling.
- Risks/study notes: the header is intentionally incomplete yet huge; names encode SoC scoping and semantics, so using the wrong generation’s constant is the main hazard. It is purely declarative, meaning sequencing logic lives elsewhere and must interpret “OPTION”, “STATUS”, “DURATION”, and “STEP” registers correctly.
