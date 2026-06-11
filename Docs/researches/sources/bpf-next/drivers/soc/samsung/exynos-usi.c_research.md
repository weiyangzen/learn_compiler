# Research: sources/bpf-next/drivers/soc/samsung/exynos-usi.c

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/samsung/exynos-usi.c`
Purpose: Configures Samsung Exynos USI blocks to expose UART/SPI/I2C functionality and optionally keeps clocks running for RX/HWACG needs.

Important symbols/configuration: `struct exynos_usi_variant` differentiates USIv1 vs USIv2 capabilities, SW_CONF masks, clock names, and valid mode range. `exynos_usi_set_sw_conf()` writes protocol selection into a sysreg offset obtained from `samsung,sysreg`. USIv2 additionally needs local USI block enable/reset handling in `exynos_usi_enable()`. Probe parses `samsung,mode`, optional `samsung,clkreq-on`, gets clocks, maps registers for USIv2, configures the block, registers cleanup via `devm_add_action_or_reset()`, and populates child protocol devices.

Dependencies/integration: DT bindings from `dt-bindings/soc/samsung,exynos-usi.h`, syscon regmap, clock bulk API, platform child population, and PM resume reconfiguration.

Risks/study notes: Mode validation is variant-specific. USIv1 leaves clocks prepared/enabled after configuration, whereas USIv2 toggles them around register writes and resets on cleanup. Resume only reconfigures, relying on devres state for the rest.
