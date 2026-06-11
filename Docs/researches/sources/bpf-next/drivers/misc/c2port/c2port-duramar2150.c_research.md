# Research: sources/bpf-next/drivers/misc/c2port/c2port-duramar2150.c

Source group: `group-002301-290d990e8ff3`
Grouped report: `Docs/researches/groups/group-002301-290d990e8ff3_research.md`

## `sources/bpf-next/drivers/misc/c2port/c2port-duramar2150.c`
- Purpose: hardware transport for the Eurotech Duramar 2150, mapping generic C2 bit-banging operations onto fixed x86 I/O ports.
- Key symbols: `DATA_PORT`/`DIR_PORT` and `C2D`/`C2CK` define the electrical interface; `duramar2150_c2port_ops` supplies line-direction and line-state callbacks plus flash geometry (`512 * 30` bytes).
- Dependencies/integration: registers with the generic core via `c2port_device_register("uc", ...)`; uses legacy port I/O (`inb/outb`) and reserves the 0x325-0x326 region.
- Risks: global `update_lock` serializes register access but there is no device-specific state beyond the singleton. Port addresses are hard-coded. Geometry is trusted, not discovered.
- Study notes: access-off explicitly forces both lines to input/high-Z, matching the comment that this matters electrically when idle.
