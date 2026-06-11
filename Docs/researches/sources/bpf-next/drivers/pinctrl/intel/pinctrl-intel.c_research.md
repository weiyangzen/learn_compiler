# Research: sources/bpf-next/drivers/pinctrl/intel/pinctrl-intel.c

Source group: `group-003000-5863a2db3901`
Grouped report: `Docs/researches/groups/group-003000-5863a2db3901_research.md`

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-intel.c`
Purpose: Shared Intel pinctrl/GPIO core implementing pinctrl, pinmux, pinconf, GPIO, IRQ, suspend/resume, and optional PWM capability for many Intel SoC/PCH descriptor drivers.

Important symbols/configuration: register/bitfield definitions for `PADCFG0/1/2`, ownership, capability list, debounce, and PM state; exported helpers include `intel_pinctrl_probe*()`, group/function accessors, `intel_get_community()`, and `intel_gpio_add_pin_ranges()`. Probe flow maps each community BAR, derives features from `REVID` and `CAPLIST`, reads `PADBAR`, expands GPP metadata, registers pinctrl, then GPIO+IRQ. GPIO/IRQ path translates between pin and GPIO spaces, manages host ownership / ACPI mode / lock state, programs trigger mode in `PADCFG0`, and services shared interrupts by scanning all communities. PM path saves only in-use or direct-IRQ pads plus interrupt/host ownership state, then restores them on resume. Dependencies: Linux pinctrl/gpiolib/irq frameworks, ACPI UID matching, optional `PWM_LPSS`. Risks/study notes: behavior is heavily table-driven, so bad community/GPP metadata from descriptor files can break GPIO numbering, IRQ routing, or ownership checks. `capability_offset[]` is stack-allocated without visible zero-initialization before selective writes; although only the PWM entry is consumed and gated by `PINCTRL_FEATURE_PWM`, that coupling is subtle. Direct-IRQ save/restore logic is compensating for firmware bugs, so power-management behavior is a critical review area.
