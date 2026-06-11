# Research: sources/bpf-next/include/linux/usb/audio-v2.h

Source group: `group-003820-e9cb1968c80b`
Grouped report: `Docs/researches/groups/group-003820-e9cb1968c80b_research.md`

## `sources/bpf-next/include/linux/usb/audio-v2.h`
Purpose: USB Audio Class 2.0 descriptor and constant definitions. Important symbols include control-bit decoders `uac_v2v3_control_is_readable/writeable`, packed descriptor layouts for AC/AS/clock/terminal/feature/effect blocks, sizing macros like `UAC2_DT_FEATURE_UNIT_SIZE`, and a large set of spec enum constants for control selectors and subclass codes. Integration role is binary layout/spec encoding for parsers and gadget/device implementations that need exact descriptor formats. Risk: several descriptors use flexible arrays and comments note parser compromises (for example `bmaControls` exposed as `u8[]`), so callers must compute sizes from spec fields carefully.
