# Research: sources/bpf-next/arch/x86/kvm/debugfs.c

Source group: `group-000934-04382dee8f05`
Grouped report: `Docs/researches/groups/group-000934-04382dee8f05_research.md`

## `sources/bpf-next/arch/x86/kvm/debugfs.c`

- Purpose: exposes small x86-KVM debugfs readouts for per-vCPU timing state and per-VM MMU reverse-map statistics.
- Important symbols:
  - `kvm_arch_create_vcpu_debugfs()`: creates `guest_mode`, `tsc-offset`, optional LAPIC timer advance, and optional TSC scaling files.
  - `kvm_mmu_rmaps_stat_show()`: scans memslots/rmaps and prints histogram buckets of reverse-map list sizes for each large-page level (`4K`, `2M`, `1G`).
  - `kvm_mmu_rmaps_stat_open()/release()`: pin `struct kvm` lifetime with `kvm_get_kvm_safe()` / `kvm_put_kvm()`.
  - `kvm_arch_create_vm_debugfs()`: registers `mmu_rmaps_stat`.
- Dependencies/configuration:
  - Uses `debugfs`, `seq_file`, KVM memslot/MMU internals, LAPIC presence checks, and `kvm_caps.has_tsc_control`.
  - `mmu_rmaps_stat` is meaningful only when `kvm_memslots_have_rmaps(kvm)` is true.
- Integration role:
  - Pure observability layer; no guest-visible semantics, but valuable for diagnosing timer configuration and MMU rmap pressure/recycling behavior.
- Risks:
  - `kvm_mmu_rmaps_stat_show()` takes `slots_lock` and `mmu_lock` and iterates all memslots/rmaps, so reads can be expensive on large VMs.
  - Histogram truncates at `RMAP_LOG_SIZE - 1`; very large rmap counts are merged into the final bucket.
  - VCPU debugfs helpers assume `vcpu->arch.apic` exists when `lapic_in_kernel(vcpu)` is true.
- Study notes:
  - The file is narrowly scoped; the most interesting part is the rmap histogram logic and its lock/lifetime handling.
