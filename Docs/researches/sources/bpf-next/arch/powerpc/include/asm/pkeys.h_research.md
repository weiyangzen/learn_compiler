# Research: sources/bpf-next/arch/powerpc/include/asm/pkeys.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/pkeys.h`
- Purpose: PowerPC memory-protection-key management API for Book3S 64-bit.
- Important symbols/config: `ARCH_VM_PKEY_FLAGS`, access-mask override with execute-disable, allocation bitmap helpers, `mm_pkey_alloc/free`, `arch_override_mprotect_pkey`, `arch_set_user_pkey_access`, and `execute_only_pkey`.
- Dependencies/integration: depends on MMU feature detection, per-mm `context.pkey_allocation_map`, and Book3S 64-bit backend support.
- Risks/study notes: reserved keys are explicitly excluded from allocation; pkey 0 is kernel-associated and cannot be permission-modified by userspace, which is a key semantic constraint.
