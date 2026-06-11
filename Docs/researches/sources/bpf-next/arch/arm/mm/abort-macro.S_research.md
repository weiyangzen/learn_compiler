# Research: sources/bpf-next/arch/arm/mm/abort-macro.S

Source group: `group-000713-a87269b3b489`
Grouped report: `Docs/researches/groups/group-000713-a87269b3b489_research.md`

## `sources/bpf-next/arch/arm/mm/abort-macro.S`
Shared abort macros encapsulating the two key instruction-decoding quirks used by multiple early-abort handlers: `do_thumb_abort` handles Thumb `LDRSB`, and `teq_ldrd` recognizes ARM `LDRD` encodings whose load/store bit is misleading. Its purpose is to centralize repeated fault-classification logic used before `do_DataAbort`. Dependencies are `uaccess_disable`, `PSR_T_BIT`, and the surrounding early-abort calling convention. Study note: these macros are narrowly scoped and deliberately do not implement general decode; they only patch known ABI-significant misclassifications.
