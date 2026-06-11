# Research: sources/bpf-next/tools/testing/selftests/ir/ir_loopback.sh

Source group: `group-004621-0eb36ac0bd3b`
Grouped report: `Docs/researches/groups/group-004621-0eb36ac0bd3b_research.md`

## `sources/bpf-next/tools/testing/selftests/ir/ir_loopback.sh`
- Purpose: shell wrapper that verifies prerequisites, loads `rc-loopback`, discovers the matching `rcN`, and runs the binary loopback test.
- Important symbols/config: root check, `/sbin/modprobe -q -n rc-loopback`, `RCDEV=$(grep ...)`, `ksft_skip=4`.
- Dependencies: `modprobe`, sysfs `uevent` files, compiled `./ir_loopback`.
- Integration role: prepares kernel module state that the C test depends on.
- Risks: assumes a single `rc-loopback` instance and simple `grep -o 'rc[0-9]\+'` extraction; exits with bare `exit` on module load failure, so shell exit code depends on prior status.
- Study notes: this file is the runnable entrypoint exposed by the Makefile; the C binary alone is not self-sufficient.
