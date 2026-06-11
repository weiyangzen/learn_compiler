# Research: sources/bpf-next/mm/kasan/Makefile

Source group: `group-004001-f75fb43793fc`
Grouped report: `Docs/researches/groups/group-004001-f75fb43793fc_research.md`

## `sources/bpf-next/mm/kasan/Makefile`
Build rules for KASAN runtime and tests. It disables sanitizer recursion (`KASAN_SANITIZE := n`, `UBSAN_SANITIZE := n`, `KCOV_INSTRUMENT := n`), strips ftrace from runtime objects, sets runtime CFLAGS like `-fno-conserve-stack`, `-fno-stack-protector`, and `-DDISABLE_BRANCH_PROFILING`, and wires object lists per KASAN mode.

Important configuration switches are `CONFIG_KASAN_GENERIC`, `CONFIG_KASAN_HW_TAGS`, `CONFIG_KASAN_SW_TAGS`, `CONFIG_KASAN_KUNIT_TEST`, `CONFIG_RUST`, and `CONFIG_CC_HAS_KASAN_MEMINTRINSIC_PREFIX`. Integration role is binary-tooling critical: these flags shape compiler instrumentation and prevent recursion/ABI mismatches in runtime handlers.

Risk is build-mode sensitivity: wrong instrumentation settings can make the sanitizer recursively instrument itself or break memintrinsic coverage. Study note: this file explains why runtime `.c` files are hand-built with special compiler options.
