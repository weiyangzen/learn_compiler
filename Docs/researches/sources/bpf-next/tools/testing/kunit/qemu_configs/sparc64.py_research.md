# Research: sources/bpf-next/tools/testing/kunit/qemu_configs/sparc64.py

Source group: `group-004571-3ab8bf3ed623`
Grouped report: `Docs/researches/groups/group-004571-3ab8bf3ed623_research.md`

## `sources/bpf-next/tools/testing/kunit/qemu_configs/sparc64.py`
Purpose: 64-bit SPARC config. Important config enables PCI and SUNSU serial console, uses `arch/sparc/boot/image`, and adds `kunit_shutdown=poweroff` on the kernel cmdline.

Dependency is `QemuArchParams`. Integration role is the SPARC64 boot recipe with explicit shutdown semantics. Risk/study note: lowercase `image` path differs from other arch naming conventions and is easy to mistype elsewhere.
