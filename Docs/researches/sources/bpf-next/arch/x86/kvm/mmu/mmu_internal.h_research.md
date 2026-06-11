# Research: sources/bpf-next/arch/x86/kvm/mmu/mmu_internal.h

Source group: `group-000937-9d56db7f5889`
Grouped report: `Docs/researches/groups/group-000937-9d56db7f5889_research.md`

## `sources/bpf-next/arch/x86/kvm/mmu/mmu_internal.h`
- Purpose: private MMU header defining internal helpers, key data structures, page-fault state, and cross-file contracts used by `mmu.c` and related MMU code.
- Important symbols:
  - Generic page-table math macros: `__PT_BASE_ADDR_MASK`, `__PT_INDEX`, `__PT_LVL_ADDR_MASK`, `__PT_ENT_PER_PAGE`.
  - `INVALID_PAE_ROOT` / `IS_VALID_PAE_ROOT` capture the special semantics of PAE roots versus normal root HPAs.
  - `struct kvm_mmu_page`: central shadow/TDP page descriptor with role, gfn, SPTE page pointer, translation shadowing, root refcounting, unsync state, parent tracking, NX-hugepage tracking, and TDP-specific fields.
  - `struct kvm_page_fault`: normalized fault descriptor passed through page-fault handlers, with decoded error bits, page-size goals, memslot/PFN outputs, and private-memory state.
  - Return-value enum `RET_PF_*` standardizes page-fault outcomes across fast path, MMIO, emulation, retry, and fixup flows.
- Dependencies:
  - Pulls in `linux/kvm_host.h`, `asm/kvm_host.h`, and public `mmu.h`; this header sits above implementation files but below broader KVM/x86 interfaces.
  - Uses many types defined elsewhere: `union kvm_mmu_page_role`, `union kvm_cpu_role`, `struct kvm_rmap_head`, `kvm_pfn_t`, `gfn_t`, page-size constants, PF error bits.
- Integration role:
  - Serves as the shared contract between the MMU core and adjacent code such as TDP MMU, SPTE helpers, and generated paging templates.
  - Encodes assumptions needed by fault handling, hugepage logic, TDX/external page tables, and private/shared-memory flows.
- Notable implementation details:
  - `kvm_mmu_page` is deliberately layout-sensitive; comments call out cacheline packing and config-specific union overlays.
  - `kvm_mmu_alloc_external_spt()` and `is_mirror_sp()` expose TDX/mirrored-private-EPT support without forcing generic code to understand external page contents.
  - `kvm_mmu_do_page_fault()` constructs `struct kvm_page_fault`, strips direct-map alias bits from GFNs, dispatches to TDP or current MMU handler, and converts unexpected private-memory emulation into userspace memory-fault exits.
- Risks:
  - This header carries tight semantic coupling: small field or flag changes can silently break lockless assumptions, role comparisons, or trace/ABI expectations.
  - The unions inside `kvm_mmu_page` depend on mode-specific usage being correct; misuse across TDP/shadow paths would be hard to diagnose.
  - `RET_PF_*` values are exported to tracepoints, so renumbering or semantic drift has tooling impact.
- Study notes:
  - Start here before reading `mmu.c`; `struct kvm_mmu_page` and `struct kvm_page_fault` explain most of the state transitions in the implementation.
  - Treat `kvm_mmu_do_page_fault()` as the canonical fault-entry normalizer.
  - Pay attention to comments around mirrored SPs, guest_memfd/private memory, and direct-bit masking; those explain newer aliasing/private-memory behavior.
