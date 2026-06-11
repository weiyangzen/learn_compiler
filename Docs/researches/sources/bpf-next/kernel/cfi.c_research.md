# Research: sources/bpf-next/kernel/cfi.c

Source group: `group-003907-67ccad8590c1`
Grouped report: `Docs/researches/groups/group-003907-67ccad8590c1_research.md`

## `sources/bpf-next/kernel/cfi.c`
Purpose: CFI failure reporting and CFI metadata support, including BPF JIT-related type hashes and trap-address lookup.

Important symbols/configuration:
- `bool cfi_warn __ro_after_init = IS_ENABLED(CONFIG_CFI_PERMISSIVE);` selects warn-vs-bug behavior after CFI violations.
- `report_cfi_failure()` logs the violating call site, optional target, and expected type hash, then returns either `BUG_TRAP_TYPE_WARN` or `BUG_TRAP_TYPE_BUG`.
- `DEFINE_CFI_TYPE(cfi_bpf_hash, __bpf_prog_runX)` and `DEFINE_CFI_TYPE(cfi_bpf_subprog_hash, __bpf_callback_fn)` publish type hashes for BPF JIT code to match indirect-call CFI expectations.
- Under `CONFIG_ARCH_USES_CFI_TRAPS`, `is_cfi_trap()` resolves whether an address belongs to `__kcfi_traps` in core kernel or module trap sections.
- Under `CONFIG_MODULES`, `module_cfi_finalize()` scans ELF sections to populate per-module `kcfi_traps` bounds.

Dependencies:
- Depends on Clang CFI/kCFI infrastructure, bug trap handling, ELF/module loader code, and BPF function type definitions.
- Uses RCU-safe module lookup in `is_module_cfi_trap()`.

Integration role:
- Central runtime reporting path for CFI violations.
- Supplies architecture-specific BPF JITs with canonical CFI type identifiers.
- Lets trap handlers distinguish intentional CFI trap sites from other addresses.

Risks:
- Trap lookup is linear over trap arrays; acceptable only if trap counts remain modest.
- `cfi_warn` being permissive changes violations from fatal to warning, which affects exploit resistance.
- BPF JIT correctness depends on matching these exported type hashes exactly.

Study notes:
- The two `extern typeof(*(fnptr)0)` declarations are fake function declarations used only to derive stable CFI type metadata.
- Module support is conditional and entirely section-name driven via `"__kcfi_traps"`.
