# Research: sources/bpf-next/drivers/input/mouse/focaltech.c

Source group: `group-002027-2b4e6041a859`
Grouped report: `Docs/researches/groups/group-002027-2b4e6041a859_research.md`

## `sources/bpf-next/drivers/input/mouse/focaltech.c`
Purpose: PS/2 FocalTech touchpad driver with a minimal PNP-ID-based detector and a protocol implementation for 6-byte multitouch packets. Key symbols are `focaltech_detect()`, the packet-type constants (`FOC_TOUCH`, `FOC_ABS`, `FOC_REL`), state structs for per-finger tracking, packet handlers, protocol switch/reset helpers, and `focaltech_init()` which overrides core rate/resolution/scale hooks with no-ops to avoid confusing hardware. Dependencies: `psmouse` core, `libps2`, MT input APIs, and PNP ID matching through `psmouse_matches_pnp_id()`. Integration role: `psmouse-base.c` always probes for this hardware first because even failed full support requires detection to avoid later probes upsetting the device; successful init installs a custom packet handler and disables generic tuning behavior. Risks/study notes: comments explicitly say the protocol is not fully understood, there is limited packet validation, x/y maxima are derived from register 2 with a “not sure whether this is 100% correct” note, and reconnect support only re-enters protocol mode.
