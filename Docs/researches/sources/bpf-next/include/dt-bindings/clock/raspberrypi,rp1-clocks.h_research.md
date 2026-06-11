# Research: sources/bpf-next/include/dt-bindings/clock/raspberrypi,rp1-clocks.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/raspberrypi,rp1-clocks.h`
Purpose: RP1 clock ID list for Raspberry Pi’s southbridge-style chip. Key symbols: PLL cores/outputs, system/peripheral clocks, GP clocks, video/DPI clocks, RP1B0-only extra outputs, and DSI byteclocks. Dependencies: none. Integration: drivers can request RP1-managed clocks by stable ID. Risks/study: header guard name is nonstandard and not `_H__`-suffixed; comments explicitly split DSI clocks as driver-managed.
