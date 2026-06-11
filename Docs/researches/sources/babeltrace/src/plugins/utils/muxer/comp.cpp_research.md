# Research: sources/babeltrace/src/plugins/utils/muxer/comp.cpp

Source group: `group-000037-eaba1b44bad7`
Grouped report: `Docs/researches/groups/group-000037-eaba1b44bad7_research.md`

## `sources/babeltrace/src/plugins/utils/muxer/comp.cpp`
- Purpose: C++ filter component front-end for the muxer plugin; sets up ports and rejects parameters.
- Important symbols/config: `bt2mux::Comp`, constructor, `_getSupportedMipVersions()`, `_inputPortConnected()`, `_addAvailInputPort()`. It always adds one spare input port and one `"out"` port.
- Dependencies: Babeltrace C++ wrapper (`UserFilterComponent`), `fmt`, logging macros, `MsgIter`.
- Integration role: component-class object that manages dynamic fan-in topology; actual ordering logic lives in `MsgIter`.
- Risks: no parameters are allowed, so any future config extension is a breaking change unless constructor logic changes. Port naming is positional (`in0`, `in1`, ...), so any external logic should not assume stable semantic names.
- Study notes: design pattern is “always keep one unconnected input port available”; connection callback grows capacity.
