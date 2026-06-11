# Research: sources/bpf-next/include/linux/dpll.h

Source group: `group-003754-0cf58de50e75`
Grouped report: `Docs/researches/groups/group-003754-0cf58de50e75_research.md`

## `sources/bpf-next/include/linux/dpll.h`
Defines the generic DPLL subsystem API: device and pin operation tables, property/range structs, notifier payloads, object reference tracking, registration, and netdev/fwnode association helpers. Important symbols are `struct dpll_device_ops`, `struct dpll_pin_ops`, `struct dpll_pin_properties`, `dpll_device_get/register/unregister()`, `dpll_pin_get/register/unregister()`, and notifier registration. Dependencies include UAPI DPLL enums, device/netlink/netdevice/notifier/rtnetlink types and config-gated tracker support; integration role is the kernel framework for exposing clock/PLL topology and controls to netlink clients. Risks/study notes: most behavior is callback-driven, reference tracking changes shape with `CONFIG_DPLL_REFCNT_TRACKER`, some helpers become no-ops under `!CONFIG_DPLL`, and many ops take both pin and device private contexts, so lifetime/ownership must be carefully paired.
