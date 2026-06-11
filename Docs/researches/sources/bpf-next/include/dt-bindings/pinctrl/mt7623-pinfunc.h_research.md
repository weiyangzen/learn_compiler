# Research: sources/bpf-next/include/dt-bindings/pinctrl/mt7623-pinfunc.h

Source group: `group-003734-3516dddcee52`
Grouped report: `Docs/researches/groups/group-003734-3516dddcee52_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/mt7623-pinfunc.h`
- Purpose: MT7623 pinmux binding definitions for DTS consumers. The file maps human-readable pin/function names to encoded `(pin | mux)` values.
- Important symbols/configuration: naming is verbose and signal-oriented: `MT7623_PIN_<N>_<PINNAME>_FUNC_<FUNCNAME>`. This preserves both the physical pad label and the selected function. Visible coverage includes PWRAP, SPI0/1/2, UARTs, I2C, I2S/PCM, MSDC, HDMI/CEC, PCIe wake/reset/clkreq, Ethernet G2 MAC pins, external SDIO, JTAG, PWM, MIPI, and wireless coexistence/control signals.
- Dependencies: includes `<dt-bindings/pinctrl/mt65xx.h>` and relies on `MTK_PIN_NO()`. The encoded values are intended for MediaTek pinctrl bindings, not standalone software use.
- Integration role: board DTS files can choose muxing with clear pin provenance, which is especially useful on this SoC because many pins have platform-routing roles beyond basic GPIO, including PCIe, Ethernet, HDMI, and storage.
- Risks: several pads intentionally define swapped input/output alternatives on the same ball (`SPI*_MI` vs `SPI*_MO`, `URXD` vs `UTXD`), so review must check both pin name and selected function, not just the peripheral name. The file also uses non-contiguous pin coverage in the visible content, so scripts must not assume every numeric pin has an adjacent declaration or identical naming pattern.
- Study notes: compared with the phone/tablet SoCs above, this header exposes more board/SoC-integration signals such as PCIe, Ethernet MAC, and external storage buses. The naming style is friendlier for hardware bring-up because the original pad name remains embedded in every macro.
