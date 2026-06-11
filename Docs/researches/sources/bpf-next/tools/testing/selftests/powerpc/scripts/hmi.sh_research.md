# Research: sources/bpf-next/tools/testing/selftests/powerpc/scripts/hmi.sh

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/scripts/hmi.sh`
Purpose: shell script to inject Harmless Hypervisor Maintenance Interrupts via SCOM tools and wait for recovery events. It discovers `getscom`/`putscom`, parses OPAL msglog for chip/core pairs, verifies the FIR register is zero, injects a recoverable error, then polls `dmesg` for expected HMI count. Dependencies: external xscom-utils, `ppc64_cpu`, `/sys/firmware/opal/msglog`, `/dev/kmsg`, and a POWER platform with OPAL firmware interfaces. Integration role: operational test harness rather than C selftest, aimed at exercising platform HMI recovery paths. Risks/study notes: parsing is intentionally “fragile” per the comment, hard-codes `expected_hmis=8`, mutates global CPU snooze delay with a trap-based restore, and is unsafe on non-matching firmware/platform setups.
