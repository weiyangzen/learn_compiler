# Research: sources/bpf-next/drivers/pwm/Kconfig

Source group: `group-003115-9a2a0dee5d19`
Grouped report: `Docs/researches/groups/group-003115-9a2a0dee5d19_research.md`

## `sources/bpf-next/drivers/pwm/Kconfig`
- Purpose: top-level Kconfig menu for the Linux PWM subsystem plus per-controller driver enablement.
- Important configuration: `PWM` enables the core; `PWM_DEBUG` adds validation/logging paths used heavily in `core.c`; `PWM_PROVIDE_GPIO` exposes waveform-capable chips as GPIO providers; many driver `config PWM_*` entries encode bus/arch dependencies and module names.
- Dependencies/integration: several entries `select` helper subsystems such as `REGMAP_MMIO`, `REGMAP_I2C`, `AUXILIARY_BUS`, `STMP_DEVICE`, and Rust support through `PWM_TH1520` -> `RUST_PWM_ABSTRACTIONS`.
- Risks: Kconfig is the feature gate for optional core behaviors, so debug/GPIO/chardev expectations differ by config; some entries encode non-obvious constraints like paired module/built-in requirements or ACPI/OF exclusivity.
- Study notes: for this subset, the visible drivers map directly to named configs in this file; `RUST_PWM_ABSTRACTIONS` shows the core is already accommodating Rust PWM drivers.
