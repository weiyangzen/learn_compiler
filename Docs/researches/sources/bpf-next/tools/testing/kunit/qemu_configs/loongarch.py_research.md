# Research: sources/bpf-next/tools/testing/kunit/qemu_configs/loongarch.py

Source group: `group-004571-3ab8bf3ed623`
Grouped report: `Docs/researches/groups/group-004571-3ab8bf3ed623_research.md`

## `sources/bpf-next/tools/testing/kunit/qemu_configs/loongarch.py`
Purpose: LoongArch QEMU config with explicit shutdown support. Important config includes EFI stub disablement, generic PCI host, pvpanic device, serial drivers, ELF kernel path, and cmdline `console=ttyS0 kunit_shutdown=poweroff` with `-machine virt -device pvpanic-pci -cpu max`.

Dependency is `QemuArchParams`. Integration role is more specialized than most arch files because it encodes panic/shutdown signaling needs. Risk/study note: the extra QEMU device requirement means missing pvpanic support would break clean completion semantics.
