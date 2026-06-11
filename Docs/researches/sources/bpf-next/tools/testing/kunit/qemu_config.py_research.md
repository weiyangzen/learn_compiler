# Research: sources/bpf-next/tools/testing/kunit/qemu_config.py

Source group: `group-004571-3ab8bf3ed623`
Grouped report: `Docs/researches/groups/group-004571-3ab8bf3ed623_research.md`

## `sources/bpf-next/tools/testing/kunit/qemu_config.py`
Purpose: shared schema for per-architecture QEMU launch metadata. Important symbol is frozen dataclass `QemuArchParams` with fields for Linux arch, required Kconfig fragment, QEMU binary arch, kernel image path, kernel cmdline, extra QEMU args, and optional `serial`.

Dependencies are standard `dataclasses` and `typing.List`. Integration role: every file under `qemu_configs/` instantiates this type, so it is effectively the ABI between architecture definitions and the launcher logic elsewhere. Risk/study note: `extra_qemu_params` is a mutable `List[str]` even though the dataclass is frozen; callers can still mutate the list object.
