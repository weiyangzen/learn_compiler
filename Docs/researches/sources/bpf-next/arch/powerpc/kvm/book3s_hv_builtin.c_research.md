# Research: sources/bpf-next/arch/powerpc/kvm/book3s_hv_builtin.c

Source group: `group-000829-6baefab7be3b`
Grouped report: `Docs/researches/groups/group-000829-6baefab7be3b_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_hv_builtin.c`
- Purpose: built-in HV-mode support code for memory reservation, real-mode hypercalls, interrupt/IPI routing, MSR sanitization, guest interrupt injection, and per-CPU TLB flush handling.
- Important symbols/configuration: `kvm_cma_resv_ratio` early param reserves CMA memory for hash page tables; `hv_vm_count` tracks active HV VMs under `cpus_read_lock()`; `kvmppc_set_msr_hv()` forces `MSR_ME` on, `MSR_HV` off, and fixes illegal TS combinations.
- Dependencies: Linux CMA/memblock/CPU feature APIs, OPAL/XICS/XIVE, per-CPU `local_paca`, and KVM vcore state (`entry_exit_map`, `need_tlb_flush`, pending exceptions).
- Integration role: bridges low-level real-mode/host facilities with higher-level guest execution. `kvmhv_commence_exit()` coordinates vcore-wide exits; `kvmppc_read_intr()` classifies external interrupts before guest entry/exit code decides whether to stay in real mode or bounce to host.
- Risks: many paths depend on exact memory ordering (`smp_mb`, `READ_ONCE`, `cmpxchg`) and CPU feature branches; mistakes here can strand sibling threads in guest mode or lose interrupt state. `flush_guest_tlb()` is hash-only here; radix-specific flushing is elsewhere.
- Study notes: read together with `book3s_hv_p9_entry.c` for entry/exit sequencing and with `book3s_hv_rm_xics.c` for passthrough/XICS return values (`1`, `2`, `-1`, `-2`).
