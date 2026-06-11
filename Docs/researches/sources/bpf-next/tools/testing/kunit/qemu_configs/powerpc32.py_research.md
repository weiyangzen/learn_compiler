# Research: sources/bpf-next/tools/testing/kunit/qemu_configs/powerpc32.py

Source group: `group-004571-3ab8bf3ed623`
Grouped report: `Docs/researches/groups/group-004571-3ab8bf3ed623_research.md`

## `sources/bpf-next/tools/testing/kunit/qemu_configs/powerpc32.py`
Purpose: 32-bit PowerPC config aimed at beige G3 emulation. Important config enables `CONFIG_PPC32`, big endian, CUDA and PMAC Zilog serial console; QEMU uses `-M g3beige -cpu max`.

Dependency is `QemuArchParams`. Integration role is covering a distinct machine family rather than just a bitness change. Risk/study note: cmdline still says `console=ttyS0`, which may be non-obvious alongside Zilog console config.
