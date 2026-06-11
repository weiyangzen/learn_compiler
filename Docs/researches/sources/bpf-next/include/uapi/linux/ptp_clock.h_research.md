# Research: sources/bpf-next/include/uapi/linux/ptp_clock.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/ptp_clock.h`
- Purpose/integration: userspace ioctl ABI for IEEE 1588 PTP hardware clocks: capabilities, external timestamps, periodic outputs, cross-timestamping, pin muxing, and event reporting.
- Key symbols/deps: depends on `linux/ioctl.h` and `linux/types.h`; defines flag sets and valid-flag masks, time/caps structs, request structs (`ptp_extts_request`, `ptp_perout_request`), offset-measurement structs, `ptp_pin_desc`, event struct, and both legacy and v2 ioctl numbers.
- Risks/study notes: several APIs preserve old struct layouts while adding stricter flag validation in `*_REQUEST2`; comments document backward-compatible reuse of reserved space in `ptp_sys_offset_extended`; unit correctness and union interpretation matter.
