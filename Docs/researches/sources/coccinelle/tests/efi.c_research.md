# Research: sources/coccinelle/tests/efi.c

## Purpose
- This multi-case regression fixture exercises parser and transformation regression coverage inside the Coccinelle `tests/` suite.
- The file is primarily an input specimen for parser, matcher, and rewrite validation rather than a standalone program.

## Important APIs/Data Structures
- Defines callable symbols such as `efi_call_rts, efi_call_virt_check_flags, efi_call_virt_save_flags, efi_native_runtime_setup, virt_efi_get_next_high_mono_count, virt_efi_get_next_variable, virt_efi_get_time, virt_efi_get_variable, virt_efi_get_wakeup_time, virt_efi_query_capsule_caps` that give the semantic patch engine concrete syntax to match.
- Also carries declarations/prototypes like `DEFINE_SEMAPHORE, __alias` that stress declaration-only parsing paths.
- Introduces aggregate/type names `efi_runtime_work, semaphore, work_struct` for type-aware matching and pretty-print validation.
- Contains preprocessor definitions such as `pr_fmt, efi_call_virt, __efi_call_virt, efi_queue_work, arch_efi_save_flags, arch_efi_restore_flags` that feed macro-sensitive parsing paths.

## Control Flow
- Parsing starts from top-level declarations and function bodies, with `efi_call_rts` and peers acting as anchors for match discovery.
- The body includes conditional branches, alternative branches, for loops, switch dispatch, switch cases, so the matcher and pretty-printer have to preserve or reason about those control edges.
- Multiple near-duplicate cases are packed into one file, which suggests the harness is checking repeated pattern application across several syntactic variants in a single parse unit.

## Dependencies
- Direct source dependencies are the included headers `linux/bug.h, linux/efi.h, linux/irqflags.h, linux/mutex.h, linux/semaphore.h, linux/stringify.h, linux/workqueue.h, linux/completion.h, asm/efi.h`.
- At execution time this fixture depends on the Coccinelle test harness in `sources/coccinelle/testing.ml` / `testing.mli`, which pair test inputs with semantic patches and expected outputs by basename convention.

## Integration Points
- The filename integrates with the test runner through basename conventions: `testing.ml:testone` maps `foo.c` or `foo.cc` to `foo.cocci`, optional versioned variants, expected `.res`, and optional `.stdout` artifacts.
- The file contributes coverage for parser or rewrite regressions that would surface when `spatch --test`, `--ctestall`, or `--cpptestall` traverses the `tests/` tree.

## Risks
- The main risk is semantic drift between the fixture and its sibling semantic patch/expected-output files, because the source snippet itself encodes only half of the regression contract.

## Test/Build Signals
- File extension `.c` marks this as a C test asset.
- Line count is 478, which fits the pattern of a targeted regression specimen rather than production code.
- Includes present: `linux/bug.h, linux/efi.h, linux/irqflags.h, linux/mutex.h, linux/semaphore.h, linux/stringify.h, linux/workqueue.h, linux/completion.h, asm/efi.h`.
