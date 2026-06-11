# Research: sources/bpf-next/arch/arm64/kernel/efi.c

Source group: `group-000731-73a26e393be9`
Grouped report: `Docs/researches/groups/group-000731-73a26e393be9_research.md`

## `sources/bpf-next/arch/arm64/kernel/efi.c`
Purpose: arm64 EFI runtime support: runtime-region mappings, runtime-call setup/teardown, firmware exception fixup, and EFI runtime stack allocation.

Important symbols/configuration:
- Mapping policy: `region_is_misaligned()`, `create_mapping_protection()`, `efi_create_mapping()`, `efi_set_mapping_permissions()`.
- Runtime-call context management: `arch_efi_call_virt_setup()`, `arch_efi_call_virt_teardown()`.
- Fault handling: `efi_runtime_fixup_exception()`, `efi_handle_corrupted_x18()`.
- Init: `arm64_efi_rt_init()`, `efi_rt_stack_top`.
- Small policy helper: `efi_poweroff_required()`.

Dependencies:
- EFI core (`efi_mm`, `efi_virtmap_load/unload`, flags).
- Arm64 MMU/page attribute helpers, BTI support (`system_supports_bti_kernel()`), FPSIMD wrappers, vmap stacks, migration control for kthreads.

Integration role:
- Bridges generic EFI runtime handling to arm64 page attributes, TTBR0/user access state, BTI, and exception recovery.

Risks:
- Misaligned runtime regions force weaker permissions and page mappings; `code_is_misaligned` is sticky across descriptors.
- Runtime exception fixup disables EFI runtime services globally after fault and rewrites the return path to the recovery stub.
- `arch_efi_call_virt_setup()` has a split path for migratable kthreads vs ordinary callers; both must preserve CPU affinity/MM context assumptions.

Study notes:
- Mapping creation and later permission tightening are separate phases.
- The setup/teardown path is mostly about temporary address-space and FP/SIMD ownership correctness around firmware code.
