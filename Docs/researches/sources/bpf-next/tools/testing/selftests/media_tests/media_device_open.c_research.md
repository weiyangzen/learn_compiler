# Research: sources/bpf-next/tools/testing/selftests/media_tests/media_device_open.c

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/media_tests/media_device_open.c`
Purpose: one-shot media controller open/ioctl test.

Important symbols/configuration: `-d /dev/mediaX` CLI; opens device, issues `MEDIA_IOC_DEVICE_INFO`, prints `model` and `driver`.

Dependencies: `linux/media.h`, root requirement enforced via `getuid()` and `ksft_exit_skip()`.

Integration role: simplest userspace reproducer for device-open and info-query paths, intended to be looped externally during bind/unbind stress.

Risks: `media_device` buffer is uninitialized if `-d` omitted despite `argc >= 2`; does not close fd explicitly before exit; exits with `-1` rather than kselftest codes on many failures.

Study notes: more diagnostic utility than structured pass/fail selftest.
