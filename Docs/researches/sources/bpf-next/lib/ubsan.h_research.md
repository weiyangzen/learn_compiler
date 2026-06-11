# Research: sources/bpf-next/lib/ubsan.h

Source group: `group-003987-0417c2c8ad09`
Grouped report: `Docs/researches/groups/group-003987-0417c2c8ad09_research.md`

## `sources/bpf-next/lib/ubsan.h`
Purpose: local ABI header for kernel-side UBSAN runtime handlers and metadata structures. It mirrors Clang sanitizer handler numbering and payload layouts closely enough for compiler-emitted calls.

Important symbols/config: `enum ubsan_checks`, type/location/data structs, `s_max/u_max` typedefs, and `ubsan_linkage` workaround for old Clang on `CONFIG_X86_32`. Declares all exported `__ubsan_handle_*` functions consumed by compiler instrumentation.

Dependencies/integration: included by `ubsan.c` and any code needing trap-code string mapping or handler declarations. The comment explicitly ties the enum ordering to Clang’s `SanitizerHandler` ABI.

Risks/study notes: enum drift against compiler versions would be catastrophic for trap decoding. The `ubsan_linkage` calling-convention shim is ABI-critical on affected 32-bit x86 + old Clang combinations.
