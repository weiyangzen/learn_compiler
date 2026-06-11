# Research: sources/bpf-next/include/linux/regulator/machine.h

Source group: `group-003806-dfad2a687614`
Grouped report: `Docs/researches/groups/group-003806-dfad2a687614_research.md`

## `sources/bpf-next/include/linux/regulator/machine.h`
Purpose: machine/board-side configuration interface for the regulator framework. It defines consumer constraints, suspend-state behavior, notification limits, and consumer-supply mappings.

Important symbols/config: operation flags (`REGULATOR_CHANGE_*`), suspend directives, `enum regulator_active_discharge`, `struct regulator_state`, `struct notification_limit`, `struct regulation_constraints`, `struct regulator_consumer_supply`, and `struct regulator_init_data`. Constraint flags like `always_on`, `boot_on`, `apply_uV`, and detection/protection bits drive core policy.

Dependencies/integration: used by both provider registration and board/DT parsing layers; it bridges machine policy into the generic regulator core. `regulator_has_full_constraints()` is a notable global policy switch.

Risks/study notes: `regulation_constraints` is dense and easy to misconfigure; especially important are voltage/current bounds, valid ops mask, and suspend states because they directly gate consumer behavior.
