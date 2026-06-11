# Research: sources/bpf-next/drivers/clk/sunxi-ng/Makefile

Source group: `group-001186-079b6367ea0d`
Grouped report: `Docs/researches/groups/group-001186-079b6367ea0d_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/Makefile`
Build recipe for the `sunxi-ng` clock subsystem. It first assembles the shared `sunxi-ccu` core from common clock-type implementations (`ccu_div.o`, `ccu_gate.o`, `ccu_mux.o`, `ccu_nm.o`, etc.) plus reset support, then conditionally adds one module/object per SoC family.

The key integration detail is the two-level mapping: `obj-$(CONFIG_...) += sun50i-a100-ccu.o`, then `sun50i-a100-ccu-y += ccu-sun50i-a100.o`. That means each SoC driver is a thin wrapper object built from one implementation file, while the common library lives in `sunxi-ccu.o`. Risk is configuration/build skew: adding a new Kconfig symbol without both `obj-*` and `*-y` entries leaves dead config. Study note: `SUN9I_A80_CCU` is unusual because it builds three related objects.
