# Research: sources/bpf-next/tools/testing/selftests/filesystems/overlayfs/Makefile

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/overlayfs/Makefile`
Purpose: build rules for overlayfs selftests.

Important symbols/configuration: adds `-Wall`, kernel header includes, links `-lcap`; exports local headers `../wrappers.h` and `log.h`; builds `dev_in_maps` and `set_layers_via_fds`; explicitly links `set_layers_via_fds` with `../utils.c`.

Dependencies: `../../lib.mk` kselftest build framework; `utils.c` only for tests needing namespace/cap/userns helpers.

Integration role: declares the two overlayfs regression tests and their differing helper linkage.

Risks: `-lcap` is mandatory for capability-manipulating tests; missing libcap will break builds. Only one target depends on `utils.c`, so helper availability is not uniform across the directory.

Study notes: useful as the minimal map of which binaries rely on generic filesystem helper code.
