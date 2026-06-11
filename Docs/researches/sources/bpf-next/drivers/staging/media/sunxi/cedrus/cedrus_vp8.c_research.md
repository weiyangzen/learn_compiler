# Research: sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_vp8.c

Source group: `group-003340-05c19c960dd2`
Grouped report: `Docs/researches/groups/group-003340-05c19c960dd2_research.md`

## `sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_vp8.c`
Implements VP8 on the shared H.264 engine, including a large precomputed probability table, header bit parsing through hardware bit-read triggers, probability-buffer updates, frame/ref programming, loop-filter/segment/QP register setup, and coherent entropy-buffer allocation. The key integration quirk is that it intentionally replays header parsing even though userspace already parsed stateless controls, because the hardware seems to need internal state side effects. Risks are the reverse-engineered magic offsets/table layout, duplicated spec constants, and comments explicitly noting behavior that is not well understood.
