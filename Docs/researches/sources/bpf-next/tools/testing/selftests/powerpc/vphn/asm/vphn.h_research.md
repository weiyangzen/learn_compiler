# Research: sources/bpf-next/tools/testing/selftests/powerpc/vphn/asm/vphn.h

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/vphn/asm/vphn.h`
Purpose: shared VPHN constants/API declarations. Important symbols: `VPHN_REGISTER_COUNT=6`, `VPHN_ASSOC_BUFSIZE`, flag values `VPHN_FLAG_VCPU`/`VPHN_FLAG_PCPU`, and `hcall_vphn()` prototype. Integration role: documents the hypervisor-call result shape and buffers expected by `vphn.c` and tests. Study note: the associativity buffer stores a length cell followed by unpacked be32 values.
