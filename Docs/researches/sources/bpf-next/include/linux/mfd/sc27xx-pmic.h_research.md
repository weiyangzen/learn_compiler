# Research: sources/bpf-next/include/linux/mfd/sc27xx-pmic.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/sc27xx-pmic.h`
Single-function public header exposing `sprd_pmic_detect_charger_type()`. It is a narrow MFD-to-power-supply interface for charger-type detection. Risk is ABI exposure without contextual types/constants here; callers must already know the charger enum contract from elsewhere.
