# Research: sources/bpf-next/include/linux/mfd/rt5033-private.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/rt5033-private.h`
Private RT5033 MFD header with full charger/LED/PMIC/fuel-gauge register maps, bit masks, translated electrical limits, and user-visible strings. Important symbols include charger state/control masks, voltage/current min/step/max constants, separate fuel-gauge register enum, and PMIC IRQ bits. It is effectively the datasheet-to-code translation layer; risk is that unit annotations vary by domain (`uV`, `uA`, raw fields), so conversion bugs are easy if drivers mix raw selectors with physical values.
