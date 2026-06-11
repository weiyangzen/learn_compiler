# Research: sources/bpf-next/arch/s390/boot/install.sh

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/s390/boot/install.sh`
- Purpose: fallback `make install` helper for s390 kernels.
- Important symbols: warns that `${INSTALLKERNEL}` is unavailable, rotates old `vmlinuz-$1` / `System.map-$1`, copies new image and map into the target path.
- Dependencies: plain shell/coreutils.
- Integration/risk/study notes: intentionally minimal; no bootloader integration beyond file placement.
