# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt6765.h

Source group: `group-003007-862eb58f0b76`
Grouped report: `Docs/researches/groups/group-003007-862eb58f0b76_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt6765.h`
- Purpose: Paris-generation pin descriptor table for MT6765, describing pins `0..179` with mux choices and drive groups.
- Important symbols/configuration: `static struct mtk_pin_desc mtk_pins_mt6765[]`; every entry uses `MTK_PIN(pin, name, MTK_EINT_FUNCTION(...), DRV_GRPx, ...)`. `DRV_GRP4`, `DRV_GRP0`, and `DRV_FIXED` encode per-pin drive-strength class. The mux matrix spans modem handshake lines, SCP/SSPM/MCUPM/CONN debug/JTAG, SPI/I2S/UART/I2C, camera clocks, keypad, RF/BPI/MIPI control, MSDC, PWRAP, and connectivity control pins.
- Dependencies: only `"pinctrl-paris.h"`, implying this SoC uses the newer Paris pinctrl framework and its pin descriptor/type/macros.
- Integration role: supplies the SoC-specific pin catalog that the Paris pinctrl backend will combine with register-layout code elsewhere to implement GPIO, mux, and EINT behavior.
- Risks: several pins have dense overlapping debug and communication roles, so DTS misconfiguration can easily steal UART/JTAG/USB-ID functionality. Some late pins are pure connectivity/storage/control pins with `NO_EINT_SUPPORT`; pin `179` is notable for still carrying EINT index `151` rather than `NO_EINT_SUPPORT`, which is easy to overlook in review because neighboring pins mostly drop EINT support.
- Study notes: this file illustrates the Paris schema difference from older headers: no `<linux/pinctrl/pinctrl.h>` include here, explicit drive groups are part of each entry, and the array is non-`const`, unlike several sibling headers.
