# Research: sources/bpf-next/arch/riscv/kvm/vcpu_config.c

Source group: `group-000860-0232aa94ca88`
Grouped report: `Docs/researches/groups/group-000860-0232aa94ca88_research.md`

## `sources/bpf-next/arch/riscv/kvm/vcpu_config.c`
- Purpose: manages per-VCPU hypervisor configuration CSRs such as delegation masks, `HENVCFG`, and `HSTATEEN0`.
- Important symbols: `KVM_HEDELEG_DEFAULT` and `KVM_HIDELEG_DEFAULT` define the default delegation policy; `kvm_riscv_vcpu_config_ran_once()` derives runtime config from enabled guest ISA extensions.
- Configuration behavior: enables PBMT, SSTC, cache-block operation bits, ADUE, and AIA-related `HSTATEEN0` bits only when the corresponding guest ISA extensions are present.
- Debug interaction: `kvm_riscv_vcpu_config_guest_debug()` removes `EXC_BREAKPOINT` delegation when guest debugging is enabled so breakpoints trap to KVM/userspace instead of being delegated.
- Load path: `kvm_riscv_vcpu_config_load()` writes `HEDELEG`, `HIDELEG`, `HENVCFG`, and optionally 32-bit high halves and `HSTATEEN0`, again with direct CSR or NACL shmem writes.
- Integration role: `vcpu.c` loads this state before guest CSR restoration because later CSR behavior can depend on these config registers.
- Risks/study notes: the “ran once” hook is significant because some config bits are finalized only at first run after userspace ISA selection is complete.
