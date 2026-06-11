# Research: sources/bpf-next/arch/arm64/mm/mmap.c

Source group: `group-000743-32f37d6acb95`
Grouped report: `Docs/researches/groups/group-000743-32f37d6acb95_research.md`

## `sources/bpf-next/arch/arm64/mm/mmap.c`
- Purpose: arm64 VMA protection policy, `/dev/mem` physical-range validation, and dynamic adjustment of protection templates based on CPU features.
- Important symbols/config: `protection_map[]`, `gcs_page_prot`, `adjust_protection_map()`, and `vm_get_page_prot()`. Feature handling covers `ARM64_HAS_EPAN`, `lpa2_is_enabled()`, GCS (`VM_SHADOW_STACK`), MTE (`VM_MTE`), BTI (`VM_ARM64_BTI`), and pkeys (`CONFIG_ARCH_HAS_PKEYS` / `system_supports_poe()`).
- Dependencies/integration: feeds generic mmap/mprotect flows by converting `vm_flags_t` to `pgprot_t`; also cooperates with memblock for `/dev/mem` validation.
- Risks/study notes: `protection_map` is only the base template; later flag fixups add BTI, MTE memory type, and POE bits. The LPA2 path strips `PTE_SHARED` from templates, which materially changes resulting encodings.
