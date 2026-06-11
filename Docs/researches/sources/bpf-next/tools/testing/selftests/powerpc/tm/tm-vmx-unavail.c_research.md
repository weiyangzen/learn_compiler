# Research: sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-vmx-unavail.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-vmx-unavail.c`
Purpose: forces a VMX unavailable exception during a transaction and checks aborted checkpointed VMX state remains intact. Each worker seeds VMX0, waits for VMX state to be turned off by the kernel, starts a transaction, executes a VMX instruction, and on abort compares the saved register. Integration role: narrower predecessor/specialization of the broader unavailable-state tests. Risks/study notes: the test scales thread count to `4 * nproc` to increase exposure and prints raw TEXASR fields when corruption is detected.
