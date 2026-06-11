# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-apq8084.c

Source group: `group-003025-5bb0be1cb435`
Grouped report: `Docs/researches/groups/group-003025-5bb0be1cb435_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-apq8084.c`
- Purpose: Qualcomm APQ8084 pinctrl driver covering 147 GPIOs plus 6 SDC pins, with a much larger BLSP-centric mux matrix than APQ8064.
- Important symbols/configuration: `PINGROUP()` defines 8 function slots per GPIO and uses `ctl/io/intr_*` registers at `0x1000 + 0x10 * id`; interrupt programming differs from APQ8064 (`intr_ack_high = 0`, `intr_target_bit = 5`, `intr_detection_width = 2`). `SDC_PINGROUP()` uses fixed control registers `0x2044` and `0x2048`. `NUM_GPIO_PINGROUPS` is `147`.
- Dependencies: Same Linux platform/OF/module scaffolding and `pinctrl-msm.h` shared Qualcomm helpers.
- Integration role: Binds to `qcom,apq8084-pinctrl` and forwards the static `apq8084_pinctrl` description to `msm_pinctrl_probe()`.
- Risks: The mux matrix is dense and overlapping: BLSP SPI/UART/UIM/I2C, PCIe, HDMI, TSIF, MI2S, SDC, and debug signals all reuse the same pads. This file is pure declarative data, so incorrect entries will compile cleanly but cause runtime mux conflicts. Several function group lists contain many alternates for the same pins, which increases maintenance risk.
- Study notes: APQ8084 is best studied by subsystem: BLSP first, then camera/CCI, then audio, display, storage, and PCIe. The `*_groups[]` arrays show the public function-to-group mapping; `apq8084_groups[]` shows the authoritative per-pin alternate-function order.
