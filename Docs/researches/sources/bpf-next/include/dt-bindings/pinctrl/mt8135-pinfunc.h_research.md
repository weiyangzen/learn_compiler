# Research: sources/bpf-next/include/dt-bindings/pinctrl/mt8135-pinfunc.h

Source group: `group-003734-3516dddcee52`
Grouped report: `Docs/researches/groups/group-003734-3516dddcee52_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/mt8135-pinfunc.h`
- Purpose: MT8135 pin-function binding table for device tree. It defines mux constants for a broad pad set covering storage, display, camera, audio, JTAG, UART, I2C, PWM, and test/debug signals.
- Important symbols/configuration: macros use `MT8135_PIN_<N>_<PAD>__FUNC_<FUNC>` and encode mux values `0..7`. The visible table shows especially dense multifunction reuse: many pads can serve EINT lines, audio buses (`I2SIN`, `I2SOUT`, `DAC`, `PCM`), camera interface signals, DPI output, NAND/legacy storage signals, USB test IO, clock outputs, and test buses.
- Dependencies: includes `<dt-bindings/pinctrl/mt65xx.h>` for `MTK_PIN_NO()`. The binding values are pure constants; semantic correctness lives outside this file in the SoC pinctrl implementation and hardware documentation.
- Integration role: this is the DTS-facing ABI for older MT8135 boards. It is notable for exposing not just normal peripherals but many lab/factory/test alternatives (`TESTA_OUT*`, `TESTB_OUT*`, `USB_TEST_IO_*`, DSP/GPU JTAG paths), which is valuable for low-level board support and validation.
- Risks: the density of alternates is very high, so pin conflicts are easy to create unintentionally. Some macros expose legacy or obscure functions (`A_FUNC_*`, `LS*`, `CM2*`, `DSP*`, `GPU_JT*`) without inline explanation, which makes blind DTS edits risky. Because mux selectors run to `7` across many pins, off-by-one mistakes would likely compile cleanly but misroute hardware.
- Study notes: this header is older and less uniform than the newer ones: names sometimes reflect board nets, internal camera/display buses, or test functions rather than a neat peripheral taxonomy. When studying it, grouping by subsystem and pin range is more effective than reading linearly.
