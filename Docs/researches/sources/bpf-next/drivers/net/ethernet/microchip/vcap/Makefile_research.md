# Research: sources/bpf-next/drivers/net/ethernet/microchip/vcap/Makefile

Source group: `group-002595-b9e3cf936e62`
Grouped report: `Docs/researches/groups/group-002595-b9e3cf936e62_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/vcap/Makefile`
- Purpose: object composition for the generic VCAP subsystem.
- Important symbols/configuration: `obj-$(CONFIG_VCAP) += vcap.o`; `vcap-y += vcap_api.o vcap_tc.o`; `vcap-$(CONFIG_DEBUG_FS) += vcap_api_debugfs.o`; separate `vcap_model_kunit.o` for `CONFIG_VCAP_KUNIT_TEST`.
- Dependencies: Kconfig symbols `CONFIG_VCAP`, `CONFIG_DEBUG_FS`, `CONFIG_VCAP_KUNIT_TEST`.
- Integration role: packages the generic API, TC integration, optional debugfs support, and model tests into the driver build.
- Risks and study notes: debugfs support is linked into the `vcap.o` aggregate only when enabled, which matches the conditional stub pattern used by Sparx5-specific debug code.
