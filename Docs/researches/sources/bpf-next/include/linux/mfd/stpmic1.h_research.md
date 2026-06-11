# Research: sources/bpf-next/include/linux/mfd/stpmic1.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/stpmic1.h`
STPMIC1 PMIC register map with control/status/interrupt blocks, voltage field masks, pull-down/reset masks, and the shared `struct stpmic1`. It encodes both regulator programming and PMIC-global behaviors like software power-off, VIN low detection, boost/OTG control, and PONKEY shutdown timing. Risk is that many masks are register-wide policy fields rather than single-rail controls, so child drivers must coordinate writes through regmap instead of blind bit setting.
