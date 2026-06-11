# Research: sources/bpf-next/include/video/uvesafb.h

Source group: `group-003890-15e893433432`
Grouped report: `Docs/researches/groups/group-003890-15e893433432_research.md`

## `sources/bpf-next/include/video/uvesafb.h`
Uvesafb/VBE interface header containing packed VBE CRTC and mode-info structs, default mode/timeout/task limits, palette entry layout, userspace-task wrapper `uvesafb_ktask`, and driver-private `uvesafb_par` with PMI/VBE state tracking. Integration role is the kernel side of the userspace-assisted VESA framebuffer path; risks are packed BIOS ABI structs, timeout/task coordination, saved hardware-state ownership, and mode-selection flags (`UVESAFB_EXACT_*`) affecting behavior.
