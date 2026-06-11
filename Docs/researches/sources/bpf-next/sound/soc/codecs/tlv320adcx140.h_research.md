# Research: sources/bpf-next/sound/soc/codecs/tlv320adcx140.h

Source group: `group-004323-7ce940f9dab6`
Grouped report: `Docs/researches/groups/group-004323-7ce940f9dab6_research.md`

## `sources/bpf-next/sound/soc/codecs/tlv320adcx140.h`
- Purpose: register/mask/format definition header for the ADCX140 family driver.
- Important symbols/config: defines page-0 register addresses, supported PCM rates/formats, mic-bias/vref enumerations, power-control masks, TDM offset fields, and GPIO/GPO/GPI property sizing constants.
- Dependencies/integration: used throughout `tlv320adcx140.c` for regmap defaults, DAI formatting, property validation, and power/clock programming.
- Risks/study notes: this header encodes most hardware ABI assumptions; several driver validations are range-based only, so incorrect constants here would propagate broadly into DT parsing and register programming.
