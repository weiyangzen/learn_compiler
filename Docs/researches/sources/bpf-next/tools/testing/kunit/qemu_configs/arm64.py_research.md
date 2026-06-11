# Research: sources/bpf-next/tools/testing/kunit/qemu_configs/arm64.py

Source group: `group-004571-3ab8bf3ed623`
Grouped report: `Docs/researches/groups/group-004571-3ab8bf3ed623_research.md`

## `sources/bpf-next/tools/testing/kunit/qemu_configs/arm64.py`
Purpose: ARM64 variant of the QEMU launch definition. Important config: AMBA serial support, `qemu_arch='aarch64'`, compressed image path `arch/arm64/boot/Image.gz`, `-machine virt -cpu max`.

Dependency is `QemuArchParams`. Integration role mirrors the ARM file but with ARM64 image and CPU selection. Risk/study note: launcher/build code must know whether to boot compressed images directly.
