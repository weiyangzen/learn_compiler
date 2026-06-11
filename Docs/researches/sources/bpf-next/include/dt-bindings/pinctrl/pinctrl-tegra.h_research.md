# Research: sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-tegra.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-tegra.h`
Purpose: Common Tegra pinctrl property values. Important symbols: enable/disable flags, pull selectors, low-power drive divisors, and slew-rate enums. Dependencies: none. Integration: shared by Tegra DTS files for properties such as `nvidia,enable-input`, `nvidia,tristate`, pull mode, drive mode, and slew settings. Risks/study: comments define exactly which DT properties consume `TEGRA_PIN_ENABLE/DISABLE`; do not reuse these values outside the documented property set without checking driver semantics.
