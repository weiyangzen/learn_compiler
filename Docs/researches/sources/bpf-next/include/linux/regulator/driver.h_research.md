# Research: sources/bpf-next/include/linux/regulator/driver.h

Source group: `group-003806-dfad2a687614`
Grouped report: `Docs/researches/groups/group-003806-dfad2a687614_research.md`

## `sources/bpf-next/include/linux/regulator/driver.h`
Purpose: provider-side regulator framework header for PMIC/regulator drivers. It defines regulator operations, descriptors, runtime device objects, IRQ helper infrastructure, and many helper implementations for common regmap-backed regulators.

Important symbols/config: `struct regulator_ops`, `struct regulator_desc`, `struct regulator_config`, `struct regulator_dev`, `struct regulator_irq_desc`, and `struct coupling_desc`. Helper APIs such as `regulator_register()`, `regulator_enable_regmap()`, `regulator_map_voltage_*()`, and IRQ notification helpers are central integration points.

Dependencies/integration: builds on device core, notifier chains, consumer-facing enums, `regmap`, GPIO descriptors, workqueues, and coupling infrastructure. This header is the bridge between chip-specific drivers and the generic regulator core.

Risks/study notes: many descriptor fields are mutually dependent (`vsel_*`, linear tables/ranges, enable polarity, bypass, active discharge, ramp tables). Misconfigured descriptor metadata can produce silent voltage-selection bugs even when ops are generic.
