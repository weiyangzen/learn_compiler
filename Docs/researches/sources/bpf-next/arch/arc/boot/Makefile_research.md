# Research: sources/bpf-next/arch/arc/boot/Makefile

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/boot/Makefile`
Builds bootable ARC images from `vmlinux`: raw binary, gzip/lzma compressed variants, and U-Boot `uImage.*`. It derives `UIMAGE_ENTRYADDR` by parsing ELF headers with `readelf`. Risk is toolchain/host dependency (`mkimage`, `readelf`) and build reproducibility if host tooling differs.
