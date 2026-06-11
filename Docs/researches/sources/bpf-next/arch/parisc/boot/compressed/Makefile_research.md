# Research: sources/bpf-next/arch/parisc/boot/compressed/Makefile

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/boot/compressed/Makefile`
Builds the self-extracting bootloader image from `head.o`, `real2.o`, `firmware.o`, `misc.o`, and `piggy.o`, with `sizes.h` generated from `nm` output and compression selected by `suffix-y`. It depends on `LIBGCC`, per-codec kbuild helpers, and an unseen `vmlinux.scr`; main risks are that boot address math and `sizes.h` symbols must stay consistent with the linker script, and the binary-wrapper `piggy.o` path is compression-format sensitive.
