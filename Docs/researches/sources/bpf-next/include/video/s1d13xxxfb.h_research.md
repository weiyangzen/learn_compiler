# Research: sources/bpf-next/include/video/s1d13xxxfb.h

Source group: `group-003890-15e893433432`
Grouped report: `Docs/researches/groups/group-003890-15e893433432_research.md`

## `sources/bpf-next/include/video/s1d13xxxfb.h`
Register map and platform data contract for Epson S1D13xxx framebuffer drivers, centered on display timing registers, cursor/BitBLT/LUT control, and simple init-table playback via `struct s1d13xxxfb_regval`. Key integration types are `s1d13xxxfb_par` and `s1d13xxxfb_pdata`; risks are chip-family drift despite “tested on s1d13896”, PM-only fields under `CONFIG_PM`, and opaque init register arrays that likely encode board bring-up policy.
