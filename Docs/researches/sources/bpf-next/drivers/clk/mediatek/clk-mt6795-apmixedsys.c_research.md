# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6795-apmixedsys.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6795-apmixedsys.c`
- Purpose: MT6795 `apmixedsys` driver defining PLLs plus FHCTL-backed spread/frequency-hopping support, and a special `ref2usb_tx` clock.
- Important symbols/config: `plls[]` uses a local `PLL()` macro with `MT6795_CON0_EN` and `MT6795_CON0_RST_BAR`; `pllfhs[]` binds PLL IDs to FHCTL offsets and tuning masks; `clk_mt6795_apmixed_setup_md1()` clears MD1 power/isolation bits in `REG_AP_PLL_CON7`.
- Dependencies/integration: Depends on `clk-fhctl.h`, `clk-pllfh.h`, `clk-pll.h`, and MTK clock core. Probe parses `"mediatek,mt6795-fhctl"`, registers PLLFH clocks, registers `ref2usb_tx`, adds an OF provider, then performs MD1 bring-up.
- Risks: MD1 setup writes are hardware-sequenced but undocumented here; wrong ordering or future SoC revisions could break modem stability. Cleanup paths are explicit, but correctness depends on `platform_get_drvdata()` being set by registration helpers.
- Study notes: This is one of the few files here where runtime side effects matter beyond clock registration; the MD1 setup comment is operationally important.
