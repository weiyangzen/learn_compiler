# Research: sources/binutils-gdb/bfd/hosts/i386mach3.h

Source group: `group-000139-4e0d5ded2a42`
Grouped report: `Docs/researches/groups/group-000139-4e0d5ded2a42_research.md`

## `sources/binutils-gdb/bfd/hosts/i386mach3.h`
- Purpose: Mach3/i386 host configuration for traditional core support.
- Important symbols/configuration: rewrites `UPAGES` from `16` to `2` to compensate for broken system headers; hard-fails at preprocessing time if `UPAGES` is neither `2` nor `16`; defines `HOST_PAGE_SIZE=1`, `HOST_SEGMENT_SIZE=NBPG`, `HOST_MACHINE_ARCH=bfd_arch_i386`, `USRTEXT/USRSTACK`.
- Dependencies: `<machine/vmparam.h>`, `<sys/param.h>`, and the semantics of `UPAGES` in `trad-core.c` per comment.
- Integration role: normalizes Mach header quirks so shared core logic interprets user-area size correctly.
- Risks: uses a bare `FIXME!!` token instead of `#error`, which is a build-system hazard compared with the cleaner `pc532mach.h` variant.
- Study notes: the `HOST_PAGE_SIZE=1` pattern, like `dpx2.h`, indicates generic core code sometimes wants byte counts masquerading as pages.
