# Research: sources/bpf-next/tools/testing/kunit/qemu_configs/mips64.py

Source group: `group-004571-3ab8bf3ed623`
Grouped report: `Docs/researches/groups/group-004571-3ab8bf3ed623_research.md`

## `sources/bpf-next/tools/testing/kunit/qemu_configs/mips64.py`
Purpose: big-endian 64-bit MIPS config. Important config adds `CONFIG_CPU_MIPS64_R2` and `CONFIG_64BIT`, with `qemu_arch='mips64'` and `-cpu 5KEc`.

Dependency is `QemuArchParams`. Integration role is the 64-bit counterpart to `mips.py`. Risk/study note: CPU/model pairing is explicit and could become fragile if QEMU or kernel support assumptions change.
