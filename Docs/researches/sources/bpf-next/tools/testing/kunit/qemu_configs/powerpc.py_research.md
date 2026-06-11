# Research: sources/bpf-next/tools/testing/kunit/qemu_configs/powerpc.py

Source group: `group-004571-3ab8bf3ed623`
Grouped report: `Docs/researches/groups/group-004571-3ab8bf3ed623_research.md`

## `sources/bpf-next/tools/testing/kunit/qemu_configs/powerpc.py`
Purpose: 64-bit big-endian PowerPC/pseries config. Important config: `CONFIG_PPC64`, big-endian CPU, 8250 and HVC console, `qemu_arch='ppc64'`, `-M pseries -cpu power8`.

Dependency is `QemuArchParams`. Integration role is matching pseries guest expectations. Risk/study note: console choice is a bit mixed (`HVC_CONSOLE` plus `console=ttyS0`), so launcher/output behavior depends on actual guest wiring.
