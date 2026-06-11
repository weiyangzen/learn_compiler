# Research: sources/bpf-next/arch/riscv/include/asm/sections.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/sections.h`
RISC-V section boundary declarations plus text-range tests. `is_va_kernel_text()` and `is_va_kernel_lm_alias_text()` classify addresses against `_start`..`__init_data_begin` and their linear-map aliases. It depends on generic sections and `lm_alias()`, and is used by patching/unwinding/introspection code; risk is that the definition of “text” intentionally includes init text until `__init_data_begin`.
