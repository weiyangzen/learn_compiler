# Research: sources/bpf-next/lib/raid/xor/um/xor_arch.h

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/um/xor_arch.h`
- UML simply reuses the x86 arch policy by including `../x86/xor_arch.h`.
- Integration implication: user-mode Linux inherits x86 feature-selection semantics rather than defining its own XOR backend set.
