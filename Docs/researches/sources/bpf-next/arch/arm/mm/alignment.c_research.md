# Research: sources/bpf-next/arch/arm/mm/alignment.c

Source group: `group-000713-a87269b3b489`
Grouped report: `Docs/researches/groups/group-000713-a87269b3b489_research.md`

## `sources/bpf-next/arch/arm/mm/alignment.c`
Implements ARM alignment-fault handling and optional user-mode fixup/emulation, including ARM, Thumb, and Thumb-2 decoding for misaligned load/store, halfword, doubleword, and multiple-register operations. Important symbols are `do_alignment`, the `TYPE_*` result protocol, `thumb2arm`, `do_alignment_t32_to_handler`, `safe_usermode`, `/proc/cpu/alignment` support, and the low-level `get*/put*_unaligned_check` inline-asm sequences with exception-table fixups. It depends on `fault.h`, `mm.h`, `uaccess`, `cp15`, `cpu_architecture()`, and registers itself via `hook_fault_code()` in `alignment_init()`. Risks/study notes: the file explicitly says it is not portable to late-abort processors; behavior changes materially across ARMv5/v6/v7, and user-mode policy (`warn/fixup/signal/ignore`) affects ABI and safety.
