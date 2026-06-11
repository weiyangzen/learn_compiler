# Research: sources/bpf-next/drivers/net/ethernet/microchip/vcap/Kconfig

Source group: `group-002595-b9e3cf936e62`
Grouped report: `Docs/researches/groups/group-002595-b9e3cf936e62_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/vcap/Kconfig`
- Purpose: build-time configuration for the generic Microchip VCAP library and its KUnit coverage.
- Important symbols/configuration: `CONFIG_VCAP` enables the library; `CONFIG_VCAP_KUNIT_TEST` depends on `KUNIT=y && VCAP=y` and selects `DEBUG_FS`.
- Dependencies: gated under `NET_VENDOR_MICROCHIP`; test option depends on KUnit.
- Integration role: this is the switch that makes the generic `drivers/net/ethernet/microchip/vcap` code available to Sparx5 and related switch drivers.
- Risks and study notes: `VCAP_KUNIT_TEST` hard-selects debugfs support for tests, so test builds exercise debug-facing code paths that production minimal builds may omit.
