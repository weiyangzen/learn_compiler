# Research: sources/bpf-next/drivers/net/wireless/zydas/Kconfig

Source group: `group-002919-642886530bad`
Grouped report: `Docs/researches/groups/group-002919-642886530bad_research.md`

## `sources/bpf-next/drivers/net/wireless/zydas/Kconfig`
- Purpose: vendor-level Kconfig menu gate for ZyDAS wireless drivers.
- Important configuration: `config WLAN_VENDOR_ZYDAS` is a pure menu bool, defaulting to `y`, and does not itself build code.
- Dependencies/integration: when enabled, it includes `drivers/net/wireless/zydas/zd1211rw/Kconfig`, so this file is just a namespace/container for the actual device driver options.
- Risk: none in logic; the help text makes clear this is only configurator structure, not a direct kernel feature switch.
- Study notes: read this together with the sibling `Makefile`; both are top-level dispatch points into the `zd1211rw` subdirectory.
