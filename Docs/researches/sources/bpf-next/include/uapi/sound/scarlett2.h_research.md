# Research: sources/bpf-next/include/uapi/sound/scarlett2.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/uapi/sound/scarlett2.h`
Purpose: small hwdep UAPI for Focusrite Scarlett/Clarett protocol management, mainly protocol version, reboot, flash-segment selection/erase, and erase-progress polling. Integration is via versioned ioctl contract (`SCARLETT2_HWDEP_VERSION`); risk is that flash operations are destructive and segment IDs are fixed ABI.
