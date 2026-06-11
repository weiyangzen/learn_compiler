# Research: sources/bpf-next/include/uapi/linux/vt.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/vt.h`
Purpose: virtual terminal ioctl ABI. Key symbols are console limits, mode/state/resize/event structs, and ioctl numbers such as `VT_GETMODE`, `VT_ACTIVATE`, `VT_WAITEVENT`, and `VT_GETCONSIZECSRPOS`. Depends on `linux/ioctl.h` and `linux/types.h`; integration role is userspace control of Linux VTs. Risk/study note: comments note `VT_GETSTATE` limitation for consoles >=16 because state is returned in a `short`.
