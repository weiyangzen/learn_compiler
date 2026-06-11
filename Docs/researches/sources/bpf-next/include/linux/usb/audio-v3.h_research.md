# Research: sources/bpf-next/include/linux/usb/audio-v3.h

Source group: `group-003820-e9cb1968c80b`
Grouped report: `Docs/researches/groups/group-003820-e9cb1968c80b_research.md`

## `sources/bpf-next/include/linux/usb/audio-v3.h`
Purpose: USB Audio Class 3.0 descriptor and constant definitions, extending v1/v2 with high-capability descriptors, clusters, power domains, and BADD-specific values. Important symbols are the packed descriptor structs (`uac3_*`), sizing macros for feature/power-domain descriptors, and dense constant tables for segment types, channel purposes/relationships, descriptor subtypes, and BADD predefined IDs/packet sizes. Dependencies are minimal (`linux/types.h`) but integration assumes companion knowledge from `audio.h` and `audio-v2.h`. Study note: many layouts include omitted trailing fields in comments, so parser code must not assume C struct size equals descriptor size on the wire.
