# Research: sources/bpf-next/arch/x86/kvm/vmx/hyperv_evmcs.c

Source group: `group-000941-6649d61b8488`
Grouped report: `Docs/researches/groups/group-000941-6649d61b8488_research.md`

## `sources/bpf-next/arch/x86/kvm/vmx/hyperv_evmcs.c`
Purpose: defines the static mapping table from VMCS field encodings to offsets and clean-field groups within Hyper-V’s `struct hv_enlightened_vmcs` version 1 layout.

Important symbols/configuration:
- `EVMCS1_OFFSET(x)` and `EVMCS1_FIELD(number, name, clean_field)` macros build table entries keyed by `ENC_TO_VMCS12_IDX(number)`.
- `vmcs_field_to_evmcs_1[]`: dense sparse-indexed lookup table from VMCS field encoding to `{ offset, clean_field }`.
- `nr_evmcs_1_fields`: array size for bounds checks.

Dependencies:
- `"hyperv_evmcs.h"` for `struct evmcs_field`, clean-field constants, and VMCS encoding helpers.
- `offsetof`, `ARRAY_SIZE`, and the Hyper-V `struct hv_enlightened_vmcs` definition transitively.

Integration role:
- Core metadata for translating ordinary VMCS12 field accesses into the Enlightened VMCS memory layout shared with Hyper-V.
- Clean-field tagging supports Hyper-V’s “clean bits” optimization so only dirtied groups need synchronization.

Risks:
- This is ABI-critical table data: wrong offsets or wrong clean-field assignments would produce silent corruption or stale-state reuse.
- Holes are intentional; unsupported fields are omitted rather than mapped.
- Comments note fields not used by KVM or not defined in KVM, which means readers must not assume full VMCS coverage.

Study notes:
- Read this as a schema, not executable logic.
- Groupings like `HOST_GRP1`, `GUEST_GRP1`, `CONTROL_GRP2`, `CRDR`, `CONTROL_XLAT` reveal how Hyper-V batches state invalidation.
- Some fields unsupported by eVMCS v1 are still listed in comments, which helps identify nested feature gaps.
