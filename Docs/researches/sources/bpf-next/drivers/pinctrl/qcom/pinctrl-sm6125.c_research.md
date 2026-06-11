# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm6125.c

Source group: `group-003032-76ebea2cb16c`
Grouped report: `Docs/researches/groups/group-003032-76ebea2cb16c_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm6125.c`
- Purpose: SM6125 TLMM description for a larger mixed-use SoC, also tile-based (`south/east/west`) and much broader than SM6115 in audio, display, QUP, test, and RF/debug coverage.
- Important symbols/configuration: the payload is in `sm6125_pins`, the long `enum sm6125_functions`, the numerous `*_groups[]` arrays, the dense `sm6125_groups[]` table, and `sm6125_mpm_map`; `ngpios = 134` again implies `UFS_RESET` is treated as GPIO-capable.
- Dependencies/integration: same `pinctrl-msm.h` dependency model; notable metadata includes `tiles`, wakeirq map, and special pin groups for `UFS_RESET`, `SDC1_*`, and `SDC2_*`.
- Risks: this is one of the most error-prone files in the set because it mixes many narrowly named test/debug functions (`atest_usb*`, `atest_char*`, `qdss`, `qdss_cti`, `nav_pps`, `copy_gp`, `copy_phase`) with broad multiplexing overlap; duplicated group-name entries such as `qup14` on the same pin are intentional in data form but easy to misread as duplication bugs.
- Study notes: the SPDX header is dual-license, unlike most of the others; this file is a good example of Qualcomm’s “function family explosion” pattern where one logical hardware block gets many narrowly named mux selectors rather than a single umbrella function.
