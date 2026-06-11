# Research: sources/bpf-next/rust/helpers/pwm.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/helpers/pwm.c`
Purpose: Exposes PWM chip parent/drvdata helpers.

Important symbols/configuration: `rust_helper_pwmchip_parent`, `pwmchip_get_drvdata`, `pwmchip_set_drvdata`.

Dependencies/integration: Supports Rust PWM driver implementations.

Risks: Drvdata typing and parent-device lifetime remain unsafe/raw.

Study notes: Authorship comment indicates relatively recent subsystem enablement.
