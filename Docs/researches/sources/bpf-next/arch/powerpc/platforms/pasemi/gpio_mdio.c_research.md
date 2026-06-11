# Research: sources/bpf-next/arch/powerpc/platforms/pasemi/gpio_mdio.c

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pasemi/gpio_mdio.c`
Purpose: bit-banged MDIO bus driver over PA Semi GPIO pins.

Important symbols/configuration: GPIO register access helpers, `struct gpio_priv` holding `mdc_pin/mdio_pin`, manual Clause 22 transaction sequencing in `bitbang_pre()`, read/write/reset callbacks, `gpio_mdio_probe()` creating an `mii_bus`, and module init mapping `"1682m-gpio"` or `"pasemi,pwrficient-gpio"` registers.

Dependencies: phylib/MDIO core, OF MDIO registration, platform driver framework, GPIO MMIO block.

Integration role: allows Ethernet PHY management on platforms where MDIO is exposed only via GPIO lines.

Risks: timing is fixed with `udelay(1)` and may be marginal on some systems. `gpio_mdio_probe()` assumes DT properties exist and dereferences them directly. Error path uses `kfree(new_bus)` instead of `mdiobus_free(new_bus)`, which is inconsistent. Global `gpio_regs` means only one controller instance is really supported.

Study notes: good example of legacy board code preferring hand-rolled bit-banging over generic `mdio-bitbang` helpers.
