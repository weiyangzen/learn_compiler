# Research: sources/bpf-next/mm/kmsan/kmsan.h

Source group: `group-004003-9c21f5614898`
Grouped report: `Docs/researches/groups/group-004003-9c21f5614898_research.md`

## `sources/bpf-next/mm/kmsan/kmsan.h`
Purpose: internal KMSAN runtime header defining constants, core interfaces, metadata conventions, runtime-entry guards, and lightweight helpers.

Important symbols/configuration:
- Magic origin markers: `KMSAN_ALLOCA_MAGIC_ORIGIN`, `KMSAN_CHAIN_MAGIC_ORIGIN`.
- Poison flags: `KMSAN_POISON_NOCHECK`, `_CHECK`, `_FREE`.
- Metadata sizes/constants: `KMSAN_ORIGIN_SIZE`, `KMSAN_MAX_ORIGIN_DEPTH`, `KMSAN_STACK_DEPTH`.
- `struct shadow_origin_ptr` and `enum kmsan_bug_reason`.
- Context access: `DECLARE_PER_CPU(kmsan_percpu_ctx)`, `kmsan_get_context()`.
- Runtime recursion guards: `kmsan_in_runtime()`, `kmsan_enter_runtime()`, `kmsan_leave_runtime()`.
- Extra-bit packing helpers: `kmsan_extra_bits()`, `kmsan_uaf_from_eb()`, `kmsan_depth_from_eb()`.
- Metadata APIs and reporting prototypes.

Dependencies:
- Kernel IRQ/NMI/task context helpers, stack depot/trace, architecture address layout constants for module/vmalloc classification.

Integration role:
- Shared contract across all KMSAN implementation files.
- Encapsulates the critical rule that runtime code must avoid re-entering instrumented paths, with special handling for nested IRQ/NMI cases.
- Defines how UAF and origin-chain depth are packed into stack depot extra bits.

Risks:
- `kmsan_in_runtime()` is conservative in nested interrupt contexts; this avoids deadlocks but may miss some metadata events.
- Vmalloc/module address checks are purely range-based in inline helpers.
- Extra-bit encoding depends on `STACK_DEPOT_EXTRA_BITS` capacity; `core.c` enforces this with `BUILD_BUG_ON`.

Study notes:
- Read this before the `.c` files: it contains the mental model for runtime-vs-non-runtime execution and origin encoding.
- The distinction between “internal” helpers and externally callable APIs is explicit here.
