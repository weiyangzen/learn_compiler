# Research: sources/bpf-next/tools/testing/kunit/qemu_configs/sparc.py

Source group: `group-004571-3ab8bf3ed623`
Grouped report: `Docs/researches/groups/group-004571-3ab8bf3ed623_research.md`

## `sources/bpf-next/tools/testing/kunit/qemu_configs/sparc.py`
Purpose: 32-bit SPARC config. Important config disables `CONFIG_KUNIT_FAULT_TEST`, enables SUNZILOG serial console, uses zImage path, and cmdline includes `mem=256M` with matching `-m 256`.

Dependency is `QemuArchParams`. Integration role is explicitly constraining memory and disabling a test feature for this arch. Risk/study note: this file shows arch-specific test exclusions can live in Kconfig fragments, not in higher-level logic.
