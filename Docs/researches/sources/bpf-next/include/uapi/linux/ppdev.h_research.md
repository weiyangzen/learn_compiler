# Research: sources/bpf-next/include/uapi/linux/ppdev.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/ppdev.h`
- Purpose/integration: ioctl API for the userspace parallel-port driver, covering data/control/status access, claiming/releasing, IEEE1284 negotiation, timing, and flags.
- Key symbols/deps: defines `PP_IOCTL` command family, `struct ppdev_frob_struct`, and many `_IO*` commands like `PPSETMODE`, `PPCLAIM`, `PPNEGOT`, `PPGETTIME`, `PPGETMODES`, `PPGETFLAGS`.
- Risks/study notes: this header assumes ioctl/time macros/types arrive from indirect includes; obsolete commands are preserved with `OBSOLETE__IOR/_IOW` names for ABI continuity; `struct timeval` use means time ABI compatibility matters.
