# Research: sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_mpeg2.c

Source group: `group-003340-05c19c960dd2`
Grouped report: `Docs/researches/groups/group-003340-05c19c960dd2_research.md`

## `sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_mpeg2.c`
Implements MPEG-1/2 stateless setup by loading quant matrices, picture headers, coded/bounds sizes, reference/output buffer addresses, VLD addresses, and interrupt enables, then triggering the MPEG engine. Compared with H.264/H.265 it is much simpler and has no per-stream side-buffer allocation. Risk is mainly register programming correctness and reference timestamp lookup; there is no codec-specific `start/stop`, so stream lifecycle is minimal.
