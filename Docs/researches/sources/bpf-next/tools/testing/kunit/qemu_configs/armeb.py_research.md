# Research: sources/bpf-next/tools/testing/kunit/qemu_configs/armeb.py

Source group: `group-004571-3ab8bf3ed623`
Grouped report: `Docs/researches/groups/group-004571-3ab8bf3ed623_research.md`

## `sources/bpf-next/tools/testing/kunit/qemu_configs/armeb.py`
Purpose: big-endian ARM QEMU definition. Important config adds `CONFIG_CPU_BIG_ENDIAN=y` on top of the ARM virt/serial settings.

Dependency is `QemuArchParams`. Integration role is testing endian-sensitive ARM configurations without separate launcher logic. Risk/study note: it still uses `linux_arch='arm'`, so consumers must distinguish by module chosen, not by `linux_arch` alone.
