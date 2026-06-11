# Research: sources/bpf-next/tools/testing/selftests/media_tests/media_dev_allocator.sh

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/media_tests/media_dev_allocator.sh`
Purpose: manual script to test media device allocator behavior during coordinated media/audio driver unbind/bind operations.

Important symbols/configuration: takes media driver and audio driver names as `$1`/`$2`; derives device IDs from sysfs globbing; performs three bind/unbind sequences while listing `/dev/media*`.

Dependencies: USB driver sysfs layout, bash, root permissions.

Integration role: manual regression script for device node lifetime and allocator behavior when composite USB functions appear/disappear.

Risks: highly environment-specific glob assumptions (`* -*`, `*-*.1`); no error handling; stateful operations can disrupt real hardware.

Study notes: useful to understand expected `/dev/media*` persistence semantics when one of multiple related functions is removed.
