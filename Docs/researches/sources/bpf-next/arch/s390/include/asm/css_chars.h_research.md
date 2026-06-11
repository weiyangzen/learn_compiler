# Research: sources/bpf-next/arch/s390/include/asm/css_chars.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/css_chars.h`
Purpose/role: packed bitfield view of CSS general characteristics. The exported `css_general_characteristics` global holds the probed capability set.

Dependencies/integration: CCW/CIO/CHSC code can test features like `eadm`, `fcx`, `aif`, `alt_ssi`, and `util_str` through named fields instead of raw bit arithmetic. Study note: the sparse bitfield layout is entirely hardware-layout driven.
