# Research: sources/bpf-next/include/uapi/linux/pps_gen.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/pps_gen.h`
- Purpose/integration: small ioctl API for PPS generator devices, separate from timestamp-capture PPS.
- Key symbols/deps: depends on `linux/types.h` and `linux/ioctl.h`; defines `struct pps_gen_event`, `PPS_GEN_EVENT_MISSEDPULSE`, and ioctls `PPS_GEN_SETENABLE`, `PPS_GEN_USESYSTEMCLOCK`, `PPS_GEN_FETCHEVENT`.
- Risks/study notes: minimal ABI with only one documented event type in this snapshot; consumers should be ready for additional event constants later.
