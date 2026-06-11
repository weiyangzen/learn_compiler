# Research: sources/bcc/src/cc/frontends/clang/arch_helper.h

Source group: `group-000073-8fa11a25c3da`
Grouped report: `Docs/researches/groups/group-000073-8fa11a25c3da_research.md`

## `sources/bcc/src/cc/frontends/clang/arch_helper.h`
Purpose: centralizes architecture detection and callback dispatch for frontend code. Important symbols are `bcc_arch_t`, `arch_callback_t`, and `run_arch_callback`, which prefers `ARCH` from the environment and otherwise falls back to compiler target macros. Dependencies are `getenv`, `strcmp`, and compile-time arch macros like `__aarch64__`, `__riscv_xlen`, `__BYTE_ORDER__`. Integration role: `b_frontend_action.cc` uses it to pick calling-convention register names, and `loader.cc` uses it to choose the Clang target triple. Risk: mapping is string-based and incomplete by design; unknown `ARCH` values silently fall back to x86.
