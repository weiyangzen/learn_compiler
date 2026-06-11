# Research: sources/bpf-next/tools/arch/x86/include/asm/emulate_prefix.h

Source group: `group-004414-27cf9c8bd714`
Grouped report: `Docs/researches/groups/group-004414-27cf9c8bd714_research.md`

## `sources/bpf-next/tools/arch/x86/include/asm/emulate_prefix.h`
- Defines two synthetic instruction byte sequences, `__XEN_EMULATE_PREFIX` and `__KVM_EMULATE_PREFIX`, both starting with `ud2` plus ASCII tags.
- These prefixes are consumed by the instruction decoder to detect hypervisor-requested emulation markers without consulting external metadata. Risk/study point: the comment notes the KVM form is not a clean whole-instruction encoding, so downstream decoders must treat it as a special escape, not ordinary opcode flow.
