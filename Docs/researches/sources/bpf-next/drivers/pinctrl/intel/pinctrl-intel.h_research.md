# Research: sources/bpf-next/drivers/pinctrl/intel/pinctrl-intel.h

Source group: `group-003000-5863a2db3901`
Grouped report: `Docs/researches/groups/group-003000-5863a2db3901_research.md`

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-intel.h`
Purpose: Public internal header defining the shared Intel pinctrl data model, feature flags, macros, and exported core APIs used by all Intel descriptor drivers.

Important symbols/configuration: `intel_pingroup`, `intel_function`, `intel_padgroup`, `intel_community`, `intel_pinctrl_soc_data`, and `intel_pinctrl`; GPIO base policy enum (`ZERO`, `NOMAP`, `MATCH`); feature bits such as `PINCTRL_FEATURE_DEBOUNCE`, `PINCTRL_FEATURE_PWM`, `PINCTRL_FEATURE_3BIT_PAD_OWN`; constructor macros `INTEL_GPP`, `INTEL_COMMUNITY_GPPS`, `INTEL_COMMUNITY_SIZE`, `PIN_GROUP`, and `FUNCTION`. Integration role: descriptor files populate static SoC data through these macros; the core mutates copies of `intel_community` at runtime with mapped register pointers and synthesized GPP state. Risks/study notes: `PIN_GROUP` uses `__builtin_choose_expr` to distinguish scalar mode from per-pin mode arrays, which is compact but non-obvious; mistakes in macro arguments can compile cleanly yet produce wrong runtime tables.
