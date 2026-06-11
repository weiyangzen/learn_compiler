# Research: sources/bpf-next/drivers/pinctrl/vt8500/pinctrl-wmt.h

Source group: `group-003070-6250ee339a04`
Grouped report: `Docs/researches/groups/group-003070-6250ee339a04_research.md`

## `sources/bpf-next/drivers/pinctrl/vt8500/pinctrl-wmt.h`
Header for the Wondermedia pinctrl driver: it defines register-sentinel/config macros (`NO_REG`, `WMT_PINCTRL_BANK`, `WMT_PIN`, `WMT_BANK_FROM_PIN`, `WMT_BIT_FROM_PIN`), bank/group/data structs, and the `wmt_pinctrl_probe()` entry point. The key integration contract is that SoC-specific code must prefill `wmt_pinctrl_data` with MMIO bank register offsets, pin descriptors, group names, and counts before probing. Study note: the GPIO space is modeled as `nbanks * 32`, so sparse/invalid pins are only filtered by the caller’s tables, not by the macros themselves.
