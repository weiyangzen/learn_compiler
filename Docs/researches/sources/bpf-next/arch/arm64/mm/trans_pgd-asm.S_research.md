# Research: sources/bpf-next/arch/arm64/mm/trans_pgd-asm.S

Source group: `group-000743-32f37d6acb95`
Grouped report: `Docs/researches/groups/group-000743-32f37d6acb95_research.md`

## `sources/bpf-next/arch/arm64/mm/trans_pgd-asm.S`
- Purpose: transient EL2 vector table used during kexec/hibernate transitions when the normal vector table or page tables may be overwritten.
- Important symbols/config: `trans_pgd_stub_vectors`, `el1_sync_vector`, and the handlers for `HVC_SET_VECTORS`, `HVC_SOFT_RESTART`, and invalid-vector loops. The `.org` check enforces the `2K` vector-table size contract.
- Dependencies/integration: consumed by `trans_pgd.c`, which copies this stub to safe memory and installs it for EL2-mediated transition flows.
- Risks/study notes: only two HVC operations are expected; everything else returns `HVC_STUB_ERR` or spins in invalid vectors. The vector footprint limit is explicit and build-time checked.
