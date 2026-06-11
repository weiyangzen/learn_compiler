# Research: sources/bpf-next/drivers/video/fbdev/hpfb.c

Source group: `group-003485-c1d034407d7f`
Grouped report: `Docs/researches/groups/group-003485-c1d034407d7f_research.md`

## `sources/bpf-next/drivers/video/fbdev/hpfb.c`
- HP300 Topcat/Catseye framebuffer driver using DIO probing plus a special internal-Topcat path; exposes pseudocolor packed pixels, hardware colormap programming, blitter-backed fill/copy, and simple blank/sync support.
- Important symbols are the Topcat/Catseye register offsets, `topcat_blit()`, `hpfb_setcolreg()`, `hpfb_init_one()`, and the DIO probe/remove table; the singleton `fb_info` and globals (`fb_regs`, `fb_bitmask`) hold all live state.
- Risks/study notes: design is global/single-instance and merges internal + DIO discovery into one codepath; module exit only unregisters the DIO driver, so the internal-topcat init path deserves scrutiny for teardown symmetry; blitter waits are polling-only and hardware capability is inferred by writing test data into the framebuffer.
