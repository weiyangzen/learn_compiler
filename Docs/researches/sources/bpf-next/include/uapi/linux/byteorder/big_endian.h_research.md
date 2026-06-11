# Research: sources/bpf-next/include/uapi/linux/byteorder/big_endian.h

Source group: `group-003867-5f56a603ebe5`
Grouped report: `Docs/researches/groups/group-003867-5f56a603ebe5_research.md`

## `sources/bpf-next/include/uapi/linux/byteorder/big_endian.h`
Implements the UAPI byteorder conversion layer for big-endian targets. It defines compile-time and runtime conversion macros/functions between CPU, little-endian, and big-endian integer types, mostly mapping little-endian conversions to swaps and big-endian conversions to no-ops. Dependencies are `linux/stddef.h`, `linux/types.h`, and `linux/swab.h`; integration is foundational for other UAPI structs that use `__le*`/`__be*` annotated fields. Risk is mostly ABI/tooling-related: these macros rely on `__force` type annotations and correct target-endian configuration, so ad hoc redefinitions or use outside the expected sparse/type system can hide bugs.
