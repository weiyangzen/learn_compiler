# Research: sources/bpf-next/include/uapi/asm-generic/int-ll64.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/uapi/asm-generic/int-ll64.h`
- Purpose: generic fixed-width integer typedefs for ABIs where `long long` is 64-bit.
- Important symbols/config: uses GNU `__extension__` for `long long` typedefs when available.
- Dependencies/integration: counterpart to `int-l64.h` for ILP32/LL64-style ABIs.
- Risks/study notes: this choice directly affects shared-struct packing across architectures.
