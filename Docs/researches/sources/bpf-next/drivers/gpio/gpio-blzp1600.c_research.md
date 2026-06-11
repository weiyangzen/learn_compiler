# Research: sources/bpf-next/drivers/gpio/gpio-blzp1600.c

Source group: `group-001308-4b71f093de15`
Grouped report: `Docs/researches/groups/group-001308-4b71f093de15_research.md`

## `sources/bpf-next/drivers/gpio/gpio-blzp1600.c`
- Purpose: Blaize BLZP1600 MMIO GPIO controller using `gpio_generic_chip`, with optional interrupt-controller and input-debounce support.
- Important symbols/config: core register set is PL061-like (`DIR/SET/CLR/IDATA/IEN/IS/IBE/IEV/RIS/IM/MIS/IC/DB`); IRQ chip supports edge/level modes via `GPIO_IS_REG`, `GPIO_IBE_REG`, and `GPIO_IEV_REG`; `set_config()` maps `PIN_CONFIG_INPUT_DEBOUNCE` onto a simple enable bit per line in `GPIO_DB_REG`.
- Dependencies/integration/risk/study notes: platform device plus OF compatible `"blaize,blzp1600-gpio"`; interrupt support is enabled only if `interrupt-controller` is present and a parent IRQ exists; the naming of `GPIO_IM_REG` operations suggests mask semantics should be double-checked when tracing enable/disable paths.
