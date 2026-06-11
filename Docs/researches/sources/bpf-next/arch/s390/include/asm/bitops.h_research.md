# Research: sources/bpf-next/arch/s390/include/asm/bitops.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/bitops.h`
Purpose/role: s390 bit-operations customization layer, including endian-sensitive numbering rules, optimized `arch_test_bit()`, inverse-numbering helpers, and local `__flogr`/`ffs` when the compiler lacks builtins. It also wires in the generic atomic/non-atomic bitops suites.

Dependencies/integration: relies on `asm.h`, generic bitops headers, and `arch_hweight.h`. Risks/study notes: this file distinguishes normal LSB0 numbering from s390-specific MSB0 “inverse” numbering, which is easy to misuse across bitmap consumers.
