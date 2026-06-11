# Research: sources/bpf-next/arch/x86/mm/pgprot.c

Source group: `group-000950-2fe02443736a`
Grouped report: `Docs/researches/groups/group-000950-2fe02443736a_research.md`

## `sources/bpf-next/arch/x86/mm/pgprot.c`
Purpose: builds x86 `pgprot_t` values for VMAs from Linux `vm_flags`, including SME/SEV encryption and pkey bits.

Important symbols/configuration:
- `protection_map[16] __ro_after_init`: base mapping from `VM_READ/WRITE/EXEC/SHARED` combinations to x86 page protections.
- `add_encrypt_protection_map()`: post-boot rewrite to encrypt all base entries.
- `vm_get_page_prot(vm_flags_t)`: main exported translation routine.
- `CONFIG_X86_INTEL_MEMORY_PROTECTION_KEYS`: injects `_PAGE_PKEY_BIT{0..3}` from `VM_PKEY_BIT{0..3}`.

Dependencies:
- x86 page-protection constants/macros from `<asm/pgtable.h>`.
- memory-encryption helpers `pgprot_encrypted()` and `__sme_set()`.
- `__supported_pte_mask` sanitization for present entries.

Integration role:
- Central arch hook used when Linux creates or modifies user VMAs and needs the architecture-specific PTE protection template.

Risks:
- Relies on the low 4 permission bits of `vm_flags` matching the 16-entry table indexing.
- Encryption is layered twice: table rewrite and `__sme_set(val)`, so readers should distinguish “default encrypted mappings” from “SME bit enforcement”.

Study notes:
- The function is compact; the important part is the ordering: base map -> pkeys -> SME -> supported-bit mask.
