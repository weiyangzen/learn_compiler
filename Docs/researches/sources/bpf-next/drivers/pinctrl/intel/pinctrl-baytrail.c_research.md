# Research: sources/bpf-next/drivers/pinctrl/intel/pinctrl-baytrail.c

Source group: `group-002999-144a89c5fab2`
Grouped report: `Docs/researches/groups/group-002999-144a89c5fab2_research.md`

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-baytrail.c`
- Purpose: Full custom pinctrl+GPIO+IRQ driver for Intel Bay Trail, not just SoC tables; it handles muxing, pinconf, gpiochip operations, interrupt routing, and suspend/resume context.
- Important symbols/config: MMIO register model (`BYT_CONF0_REG`, `BYT_VAL_REG`, `BYT_INT_STAT_REG`, `BYT_DEBOUNCE_REG`), per-community SoC descriptors for SCORE/SUS/NCORE, mux helpers `byt_set_mux()` and `byt_get_gpio_mux()`, GPIO ops, IRQ chip/handler logic, and PM save masks `BYT_CONF0_RESTORE_MASK`/`BYT_VAL_RESTORE_MASK`.
- Dependencies/integration: uses generic Intel helper tables/functions from `pinctrl-intel.h`, ACPI IDs `"INT33B2"`/`"INT33FC"`, and a single raw spinlock `byt_lock` for register serialization; `intel_pinctrl_get_soc_data()` chooses one of several UID-specific sub-blocks.
- Risks: multiple Bay Trail quirks are encoded in logic, including alternate GPIO mux values for specific pin ranges and direct-IRQ sanity handling; misuse of direct IRQ pins as outputs is only warned, not prevented. `byt_set_soc_data()` ioremaps resource 0 for each community copy, which assumes the generic core/community model matches this hardware exposure.
- Study notes: unlike newer Intel files, this is behavior-heavy and worth reading first if studying Intel GPIO semantics: it shows how groups/functions tables interact with real register programming and how IRQ valid masks are derived from firmware state.
