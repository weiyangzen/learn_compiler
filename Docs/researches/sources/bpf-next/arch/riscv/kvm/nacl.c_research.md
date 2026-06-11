# Research: sources/bpf-next/arch/riscv/kvm/nacl.c

Source group: `group-000860-0232aa94ca88`
Grouped report: `Docs/researches/groups/group-000860-0232aa94ca88_research.md`

## `sources/bpf-next/arch/riscv/kvm/nacl.c`
- Purpose: Nested Acceleration (NACL) runtime support, including feature detection, per-CPU shared memory allocation, SBI shmem registration, and HFENCE queueing helpers.
- Important symbols: static keys `kvm_riscv_nacl_available`, `*_sync_csr_available`, `*_sync_hfence_available`, `*_sync_sret_available`, `*_autoswap_csr_available`; per-CPU `struct kvm_riscv_nacl`.
- Bring-up/teardown: `kvm_riscv_nacl_init()` probes SBI NACL, enables static keys, probes features, and allocates per-CPU shared memory pages; `kvm_riscv_nacl_exit()` frees those pages.
- CPU entry hooks: `kvm_riscv_nacl_enable()` registers this CPU’s shared-memory PA with SBI; `kvm_riscv_nacl_disable()` disables shared memory with `SBI_SHMEM_DISABLE`.
- HFENCE support: `__kvm_riscv_nacl_hfence()` finds a free shmem entry, optionally forces `nacl_sync_hfence(-1UL)` retries, and writes control/page parameters in little-endian form.
- Integration role: optional acceleration layer used by VCPU CSR save/restore, guest entry/exit, and TLB/HFENCE operations throughout the KVM stack.
- Risks/study notes: if no free HFENCE slot exists after retries, the code only warns; all per-CPU state assumes NACL shared memory is enabled on the executing CPU.
