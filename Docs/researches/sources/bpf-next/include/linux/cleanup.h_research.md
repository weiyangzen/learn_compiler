# Research: sources/bpf-next/include/linux/cleanup.h

Source group: `group-003748-f9c6bba53dea`
Grouped report: `Docs/researches/groups/group-003748-f9c6bba53dea_research.md`

## `sources/bpf-next/include/linux/cleanup.h`
Purpose: macro framework for scope-based cleanup, resource ownership transfer, and lock guards using compiler `cleanup` attributes, including `DEFINE_FREE`, `DEFINE_CLASS`, `DEFINE_GUARD`, `ACQUIRE`, and typed lock-guard variants. It integrates as generic kernel ergonomics for structured unwinding, and study should focus on the extensive inline documentation: cleanup order is reverse declaration order, mixing with `goto` is discouraged, and conditional-guard/error-pointer tricks make this header powerful but macro-dense and easy to misuse.
