# Research: sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun50i-h5.c

Source group: `group-003063-dba0b2cd99e5`
Grouped report: `Docs/researches/groups/group-003063-dba0b2cd99e5_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun50i-h5.c`
H5 pinctrl driver, closely related to H3-class layouts but with runtime handling for a known broken DT interrupt description.

Important symbols/configuration: `sun50i_h5_pins[]` covers banks A/C/D/E/F/G; two descriptors exist, `sun50i_h5_pinctrl_data_broken` (`irq_banks = 2`) and normal `sun50i_h5_pinctrl_data` (`irq_banks = 3`), both with `.irq_read_needs_mux = true` and `.disable_strict_mode = true`; probe calls `platform_irq_count()` and branches on 2 vs 3 IRQs, warning on the broken DT case.

Dependencies/integration: shared sunxi core plus DT-compatible `"allwinner,sun50i-h5-pinctrl"`; runtime behavior depends on IRQ resources described in the device tree, not just the compatible.

Risks: unusual probe-time DT compatibility shim preserves old broken trees but complicates assumptions; returning `-EINVAL` for unexpected IRQ counts makes DT correctness mandatory outside the known 2/3 cases; permissive strict-mode disable again hints at overlapping mux constraints.

Study notes: this file is notable less for the table than for the compatibility workaround; it demonstrates how pinctrl drivers sometimes encode DT migration policy.
