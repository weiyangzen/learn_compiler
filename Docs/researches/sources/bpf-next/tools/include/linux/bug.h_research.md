# Research: sources/bpf-next/tools/include/linux/bug.h

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/include/linux/bug.h`
- Very small build-bug helper defining `BUILD_BUG_ON_ZERO(e)` as an invalid bitfield-width trick.
- Integration role: compatibility shim for code using the older/smaller bug macro surface.
- Study note: newer compile-time assertion helpers live in `linux/build_bug.h`.
