# Research: sources/binutils-gdb/config/tls.m4

Source group: `group-000167-d49da3a65c18`
Grouped report: `Docs/researches/groups/group-000167-d49da3a65c18_research.md`

## `sources/binutils-gdb/config/tls.m4`
Implements three TLS-related probes: `GCC_CHECK_TLS`, `GCC_CHECK_CC_TLS`, and `GCC_CHECK_EMUTLS`. `GCC_CHECK_TLS` is the most comprehensive: it enables the `tls` configure option, tests `__thread` with runtime and static-link variants, tries thread-link flags (`''`, `-pthread`, `-lpthread`), and verifies libc-level TLS isolation across threads before defining `HAVE_TLS`; the cross-compile branch falls back to compile/link heuristics, including shared-library TLS checks on Linux-like hosts. `GCC_CHECK_CC_TLS` only verifies compiler/assembler acceptance and defines `HAVE_CC_TLS`, while `GCC_CHECK_EMUTLS` scans generated assembly for `__emutls_get_address` and defines `USE_EMUTLS`. This is central to thread-local ABI capability selection, and risks include cross-compile uncertainty, dependence on runtime tests, and host-specific linker flag sensitivity.
