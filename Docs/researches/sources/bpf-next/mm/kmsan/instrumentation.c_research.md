# Research: sources/bpf-next/mm/kmsan/instrumentation.c

Source group: `group-004003-9c21f5614898`
Grouped report: `Docs/researches/groups/group-004003-9c21f5614898_research.md`

## `sources/bpf-next/mm/kmsan/instrumentation.c`
Purpose: compiler-inserted KMSAN hook implementations (`__msan_*`) for loads/stores, intrinsics, locals, warnings, and function parameter/return metadata plumbing.

Important symbols/configuration:
- Metadata pointer getters:
  - generic size: `__msan_metadata_ptr_for_load_n/store_n`
  - fixed sizes via `DECLARE_METADATA_PTR_GETTER(1|2|4|8)`.
- Inline asm store handling: `__msan_instrument_asm_store()`.
- Intrinsic replacements: `__msan_memmove()`, `__msan_memcpy()`, `__msan_memset()`.
- Origin handling: `__msan_chain_origin()`.
- Local variable lifecycle: `__msan_poison_alloca()`, `__msan_unpoison_alloca()`.
- Error and function context plumbing: `__msan_warning()`, `__msan_get_context_state()`.
- Helper TLS accessors: `get_param0_metadata()` / `set_retval_metadata()`.

Dependencies:
- Compiler-generated calling convention around `struct kmsan_context_state`.
- Public runtime helpers from `kmsan.h`, user access save/restore, stack depot for alloca origins.

Integration role:
- This is the ABI surface Clang’s `-fsanitize=kernel-memory` instrumentation calls into.
- It maps language/runtime events into KMSAN shadow/origin semantics while preserving function return metadata.
- Inline asm and intrinsics get conservative handling to avoid missed initializations and false positives.

Risks:
- These symbols must exactly match compiler expectations; signature or semantic drift would break instrumented code.
- `__msan_instrument_asm_store()` is best-effort and may under-model complex asm outputs.
- `__msan_memset()` always unpoisons destination because value shadow for `c` is unavailable here.
- `__msan_poison_alloca()` uses return addresses and optional frame-pointer fast path; quality of origin info depends on config.

Study notes:
- This file is the best entry point for understanding KMSAN’s compiler ABI.
- The TLS-based parameter/retval metadata path is why tests around parameter passing differ under `CONFIG_KMSAN_CHECK_PARAM_RETVAL`.
