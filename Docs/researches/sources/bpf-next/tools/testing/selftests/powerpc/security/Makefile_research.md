# Research: sources/bpf-next/tools/testing/selftests/powerpc/security/Makefile

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/security/Makefile`
Purpose: build manifest for PowerPC security selftests. Important configuration: generates `rfi_flush`, `entry_flush`, `uaccess_flush`, and `spectre_v2`; also installs `mitigation-patching.sh`; adds kernel header includes and per-target deps like `branch_loops.S` and `flush_utils.c`. Integration role: wires security tests into kselftest infrastructure via `../../lib.mk` and `../flags.mk`. Risks/study notes: `spectre_v2` is forced `-m64`, so this subset assumes 64-bit build support for that binary.
