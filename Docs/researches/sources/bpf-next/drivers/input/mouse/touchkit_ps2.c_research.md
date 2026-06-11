# Research: sources/bpf-next/drivers/input/mouse/touchkit_ps2.c

Source group: `group-002028-58a223526bd9`
Grouped report: `Docs/researches/groups/group-002028-58a223526bd9_research.md`

## `sources/bpf-next/drivers/input/mouse/touchkit_ps2.c`
- Purpose: tiny PS/2 touchscreen detector/handler for eGalax TouchKit devices.
- Important symbols/config: detection command constants, coordinate extract macros, `touchkit_ps2_detect()`, and `touchkit_ps2_process_byte()` for fixed 5-byte packets.
- Dependencies/integration/risk: depends on `psmouse` and `libps2`; integrates by repurposing a `psmouse` instance into an absolute `BTN_TOUCH` device with vendor/name set on success; risk is low complexity but protocol handling is rigid, with no resync/error recovery beyond packet length and handshake validation.
