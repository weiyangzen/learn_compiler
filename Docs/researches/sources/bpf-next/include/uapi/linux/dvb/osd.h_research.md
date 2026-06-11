# Research: sources/bpf-next/include/uapi/linux/dvb/osd.h

Source group: `group-003869-f5816dcce4f5`
Grouped report: `Docs/researches/groups/group-003869-f5816dcce4f5_research.md`

## `sources/bpf-next/include/uapi/linux/dvb/osd.h`
- Deprecated on-screen-display command protocol: `OSD_Command` enumerates a command language, `osd_cmd_t` packages coordinates/color/user pointer payload, `osd_raw_window_t` selects window/storage formats, and `OSD_SEND_CMD`/`OSD_GET_CAPABILITY` are the entrypoints.
- Integration is legacy decoder-attached OSD hardware; the ABI is fragile because one struct multiplexes many command-specific meanings and includes `void __user *data`, so compat handling and command-specific interpretation are the main study areas.
