# Research: sources/bpf-next/tools/testing/kunit/qemu_configs/mipsel.py

Source group: `group-004571-3ab8bf3ed623`
Grouped report: `Docs/researches/groups/group-004571-3ab8bf3ed623_research.md`

## `sources/bpf-next/tools/testing/kunit/qemu_configs/mipsel.py`
Purpose: little-endian 32-bit MIPS config. Important config is the LE analogue of `mips.py`, again with Malta and serial/reset support.

Dependency is `QemuArchParams`. Integration role is providing 32-bit little-endian coverage. Risk/study note: because these config files differ mostly in embedded Kconfig text, drift between them is easy to miss.
