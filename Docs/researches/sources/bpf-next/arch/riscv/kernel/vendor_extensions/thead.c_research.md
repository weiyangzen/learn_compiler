# Research: sources/bpf-next/arch/riscv/kernel/vendor_extensions/thead.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/vendor_extensions/thead.c`
Declares T-Head vendor extension metadata, currently `xtheadvector`, and provides `disable_xtheadvector()` to clear that bit from all possible CPUs and the all-harts aggregate bitmap.

Integration role is notable because it includes a runtime mutator, not just metadata. That suggests other code may disable T-Head vector support globally when unusable.
