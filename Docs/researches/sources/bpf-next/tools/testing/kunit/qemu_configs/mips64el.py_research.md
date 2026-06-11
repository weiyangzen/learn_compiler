# Research: sources/bpf-next/tools/testing/kunit/qemu_configs/mips64el.py

Source group: `group-004571-3ab8bf3ed623`
Grouped report: `Docs/researches/groups/group-004571-3ab8bf3ed623_research.md`

## `sources/bpf-next/tools/testing/kunit/qemu_configs/mips64el.py`
Purpose: little-endian 64-bit MIPS config. Important config swaps in `CONFIG_CPU_LITTLE_ENDIAN=y` and uses `qemu_arch='mips64el'`, retaining Malta and `5KEc`.

Dependency is `QemuArchParams`. Integration role is endian-variant coverage with otherwise shared topology. Risk/study note: same `linux_arch='mips'` caveat as other endian variants applies.
