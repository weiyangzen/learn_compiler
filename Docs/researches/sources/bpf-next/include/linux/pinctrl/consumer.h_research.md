# Research: sources/bpf-next/include/linux/pinctrl/consumer.h

Source group: `group-003798-74f91a17cb5f`
Grouped report: `Docs/researches/groups/group-003798-74f91a17cb5f_research.md`

## `sources/bpf-next/include/linux/pinctrl/consumer.h`
- Purpose: pinctrl consumer-facing API for devices and GPIO chips.
- Important symbols/config: GPIO-side helpers (`pinctrl_gpio_request()`, direction/config ops), state APIs (`pinctrl_get()`, `pinctrl_lookup_state()`, `pinctrl_select_state()`), devm variants, PM state selection helpers, and convenience wrappers like `pinctrl_get_select_default()`.
- Dependencies/integration: bridges generic devices/GPIO chips to pinctrl core and named states from `pinctrl-state.h`. Extensive `CONFIG_PINCTRL` and `CONFIG_PM` stubs preserve portability.
- Risks: stub behavior is mostly success/no-op when pinctrl is disabled, which can hide missing configuration in non-pinctrl builds. Convenience wrappers correctly unwind on failure, so callers should prefer them over open-coded sequences.
- Study notes: this is consumer API only; it models state selection, not controller registration. Named states (`default`, `init`, `sleep`, `idle`) are the key abstraction.
