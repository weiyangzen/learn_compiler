# Research: sources/bpf-next/include/linux/mfd/stw481x.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/stw481x.h`
Small shared header for STw481x exposing a few cross-driver registers/bitfields and the core `{i2c_client, regmap}` state struct. The prominent register is `STW_CONF1`, which mixes VMMC voltage selection, powerdown, monitoring, and warning bits used by multiple subdrivers. Risk is register sharing: unrelated child drivers may touch the same bytes, making regmap update_bits discipline essential.
