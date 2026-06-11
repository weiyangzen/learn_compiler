# Research: sources/bpf-next/arch/x86/include/asm/bitops.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/bitops.h`
- Purpose: x86 bit operations implementation, including atomic/non-atomic bit twiddling and bit-scan helpers.
- Important symbols: `arch_set/clear/change/test_and_*_bit`, `constant_test_bit`, `variable_test_bit`, `__ffs`, `ffz`, `__fls`, `ffs`, `fls`, `fls64`, plus inclusion of hweight and instrumented generic layers.
- Dependencies/integration: uses `LOCK_PREFIX`, `__ASM_SIZE`, `GEN_BINARY_RMWcc`, and architecture bit-scan instructions (`bt`, `bsf`, `bsr`, `tzcnt`).
- Risks/study notes: `arch___test_and_clear_bit()` is only locally atomic by design and KVM relies on that exact behavior; constant vs variable bit-number paths produce materially different codegen.
