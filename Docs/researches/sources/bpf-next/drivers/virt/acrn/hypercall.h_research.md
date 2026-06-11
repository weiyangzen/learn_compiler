# Research: sources/bpf-next/drivers/virt/acrn/hypercall.h

Source group: `group-003506-4a19b10dfa4e`
Grouped report: `Docs/researches/groups/group-003506-4a19b10dfa4e_research.md`

## `sources/bpf-next/drivers/virt/acrn/hypercall.h`
- Purpose: internal header defining ACRN hypercall IDs and small inline wrappers.
- Important symbols/config: ID construction via `_HC_ID()`, command groups `HC_*`, wrappers such as `hcall_create_vm()`, `hcall_set_memory_regions()`, `hcall_notify_req_finish()`, and `hcall_get_cpu_state()`.
- Dependencies: `<asm/acrn.h>` for low-level `acrn_hypercall{1,2}` primitives.
- Integration role: isolates raw hypercall numbers from the rest of HSM code and gives type-specific helper names.
- Risks: wrappers do no validation and assume caller passes Service VM physical addresses where required.
- Study notes: hypercalls generally use either one or two arguments; many operations pass guest-physical addresses of kernel buffers allocated or pinned by HSM.
