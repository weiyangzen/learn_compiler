# Research: sources/bpf-next/tools/testing/selftests/media_tests/media_device_test.c

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/media_tests/media_device_test.c`
Purpose: long-running loop over `MEDIA_IOC_DEVICE_INFO` to catch use-after-free/Oops during hot-unplug/unbind.

Important symbols/configuration: random iteration count via `rand()`, 10-second sleep per iteration, same `-d` handling as open tool.

Dependencies: media controller ioctl ABI, root access, human observation of `dmesg`.

Integration role: soak/stress harness for manual hardware removal testing.

Risks: runtime length is unbounded in practice because `rand()` may be huge; minimal structured assertion logic; same uninitialized path risk if `-d` not supplied correctly.

Study notes: intended to pair with KaSan and manual device removal.
