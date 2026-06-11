# Research: sources/bpf-next/arch/arm/include/asm/opcodes.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/opcodes.h`
Purpose: core opcode representation, endianness conversion, Thumb-size detection, and inline opcode emission framework. Key symbols/config: canonical/memory conversion helpers (`__opcode_to_mem_*`, `__mem_to_opcode_*`), Thumb composition/splitting macros, `__inst_arm`, `__inst_thumb16/32`, arm-vs-thumb selection wrappers, and `arm_check_condition()`. Dependencies/integration: shared by probes, uprobes, text patching, and virtualization/secure opcode wrappers; depends on endianness config and both C/asm consumers. Risks/study notes: canonical representation intentionally overlaps ARM and Thumb, so callers must track ISA separately; BE32 Thumb-32 support is partial by design.
