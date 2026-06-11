# Research: sources/bpf-next/arch/x86/mm/tlb.c

Source group: `group-000950-2fe02443736a`
Grouped report: `Docs/researches/groups/group-000950-2fe02443736a_research.md`

## `sources/bpf-next/arch/x86/mm/tlb.c`
Purpose: x86 TLB management core, including local/remote flushes, PCID/ASID handling, PTI-aware CR3 construction, global-ASID optimization, broadcast invalidation, speculative-execution mitigations on mm switch, and temporary-mm switching.

Important symbols/configuration:
- PCID/ASID model:
  - `kern_pcid()`, `user_pcid()`
  - `build_cr3()`, `build_cr3_noflush()`
  - `struct new_asid`, `choose_new_asid()`
  - per-CPU `cpu_tlbstate*`
- Global ASID machinery:
  - `global_asid_lock`, `allocate_global_asid()`, `use_global_asid()`
  - `mm_free_global_asid()`, `consider_global_asid()`
  - `broadcast_tlb_flush()`, `finish_asid_transition()`
- Context switching:
  - `leave_mm()`
  - `switch_mm()`
  - `switch_mm_irqs_off()`
  - `initialize_tlbstate_and_flush()`
- Speculation mitigations:
  - `cond_mitigation()`
  - IBPB and L1D-flush handling via mangled `last_user_mm_spec`
- Flush paths:
  - `flush_tlb_mm_range()`
  - `flush_tlb_multi()` / `native_flush_tlb_multi()`
  - `flush_tlb_all()`
  - `flush_tlb_kernel_range()`
  - `flush_tlb_one_kernel()`, `flush_tlb_one_user()`
  - low-level `native_flush_tlb_{local,global,one_user}`
- Temporary-mm API:
  - `use_temporary_mm()`
  - `unuse_temporary_mm()`
- Debugfs tuning: `tlb_single_page_flush_ceiling`.

Dependencies:
- Hardware features: PCID, PTI, INVPCID, INVLPGB, PGE, LAM, SMT state.
- MM context fields: `ctx_id`, `tlb_gen`, `global_asid`, cpumasks.
- mmu notifier integration and tracing/accounting hooks.

Integration role:
- Central runtime synchronization layer between page-table updates and actual CPU translation caches across CPUs and address spaces.

Risks:
- Extremely subtle memory-ordering and concurrency assumptions; comments document required barriers with `switch_mm()` and shootdown.
- Lazy-TLB, PTI, global ASIDs, and temporary mms interact; misuse outside expected contexts can leave stale or unsafe translations.
- Some APIs require preemption/IRQs disabled and rely on callers honoring that.

Study notes:
- Read in this order: CR3/PCID helpers -> ASID selection -> `switch_mm_irqs_off()` -> `flush_tlb_func()` -> `flush_tlb_mm_range()`.
- Distinguish three flush domains: current mm, kernel-only mappings, and broadcast/global-ASID invalidation.
