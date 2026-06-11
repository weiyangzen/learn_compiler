# Research: sources/bpf-next/tools/testing/selftests/sparc64/drivers/drivers_test.sh

Source group: `group-004667-dc6403455824`
Grouped report: `Docs/researches/groups/group-004667-dc6403455824_research.md`

## `sources/bpf-next/tools/testing/selftests/sparc64/drivers/drivers_test.sh`
Purpose: shell wrapper that ensures the ADI kernel module is present/loaded, runs `./adi-test`, and unloads the module. Important behavior: prefers local built `adi.ko` via `insmod`, otherwise probes with `/sbin/modprobe -q -n adi`. Dependencies/integration: driven by sparc64 `run.sh` and Makefiles; expects `adi-test` in the current directory. Risks/study notes: exit status mostly reflects module load failure path; the script always attempts `./adi-test` once module handling is done.
