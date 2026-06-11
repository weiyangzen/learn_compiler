# Research: sources/bpf-next/include/uapi/linux/pps.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/pps.h`
- Purpose/integration: userspace PPS timestamp API, including capability/mode bits, time structs, fetch/bind ioctls, and explicit compat layouts.
- Key symbols/deps: depends on `linux/types.h` and `linux/ioctl.h`; defines `struct pps_ktime`, `pps_kinfo`, `pps_kparams`, compat-packed variants, mode flags (`PPS_CAPTUREASSERT`, `PPS_OFFSETCLEAR`, `PPS_TSFMT_TSPEC`), and ioctls like `PPS_GETPARAMS`, `PPS_FETCH`.
- Risks/study notes: the comments document alignment problems across 32/64-bit ABIs and explain why compat structs are packed/aligned(4); timestamp format and mode bits are central to correct interpretation.
