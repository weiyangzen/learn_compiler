# Research: sources/bpf-next/arch/powerpc/kvm/book3s_hv.c

Source group: `group-000828-86613d0591ab`
Grouped report: `Docs/researches/groups/group-000828-86613d0591ab_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_hv.c`
This is the main Book3S hypervisor-mode KVM backend. It owns VM/vCPU lifecycle, vcore scheduling, guest entry/exit, hypercall dispatch, MMU mode management (HPT vs radix), nested virtualization hooks, secure-guest hooks, debugfs, and the `kvmppc_ops` registration for HV execution.

- Important symbols/configuration:
  - Module parameters shape runtime policy: `dynamic_mt_modes`, `target_smt_mode`, `one_vm_per_core`, `nested`, and XICS-related knobs.
  - `kvmppc_pseries_do_hcall()` is the central PAPR hypercall dispatcher, including VPA, TCE, XICS, nested, radix invalidation, and secure-guest calls.
  - `kvmppc_handle_exit_hv()` and `kvmppc_handle_nested_exit()` translate trap reasons into resume, reinjection, page-fault, passthrough, or userspace exits.
  - `kvmhv_run_single_vcpu()` is the POWER9+ single-vcpu path; `kvmppc_run_vcpu()` / `kvmppc_run_core()` implement older vcore-style co-scheduling.
  - `kvmppc_update_vpas()`, `do_h_register_vpa()`, and related helpers manage pinned guest VPA/DTL/SLB-shadow buffers.
  - `kvmhv_configure_mmu()`, `kvmppc_switch_mmu_to_radix()`, `kvmppc_switch_mmu_to_hpt()`, and `kvmppc_setup_partition_table()` own MMU-mode transitions and LPCR/process-table state.
  - `kvm_ops_hv` wires all HV callbacks into the generic KVM core.
  - `kvmppc_book3s_init_hv()` / `_exit_hv()` are module init/exit.
- Dependencies:
  - Very broad: KVM core, PowerPC trap/MSR/LPCR helpers, radix/HPT MMU backends, nested guest support, XICS/XIVE interrupt models, pseries hypercalls, ultravisor/secure guest code, perf/PMU helpers, debugfs, SRCU/RCU/rcuwait, CPU topology helpers.
- Integration role:
  - This file is the coordinator for the other Book3S HV pieces. `book3s_64_mmu_radix.c` plugs in as the radix MMU backend, `book3s_64_vio.c` supplies TCE hypercalls, and the exported ops here are what generic KVM uses to run a Book3S HV VM.
- Risks:
  - Concurrency is the main hazard: `mmu_ready`, `vcpus_running`, vcore state machines, preemption accounting, rcuwait wakeups, and TLB-flush signaling all rely on subtle ordering/barrier assumptions.
  - There are sharply different execution models for pre-POWER9 multi-threaded vcores versus POWER9+ single-vcpu execution.
  - Nested-v1, nested-v2, bare metal, and pseries paths diverge materially; reading one path does not generalize to the others.
  - Secure-guest teardown (`kvmhv_svm_off`) and MMU-mode switching both require “no vcpus running” style sequencing and can return busy.
- Study notes:
  - A useful reading order is: lifecycle/init, VPA registration, hcall dispatch, guest-entry paths, exit handling, then MMU configuration.
  - Track the meaning of return codes/macros like `RESUME_GUEST`, `RESUME_PAGE_FAULT`, and `RESUME_PASSTHROUGH`; they are the file’s control-flow spine.
  - LPCR filtering and per-vcore LPCR propagation are central to understanding how guest execution mode is constrained.
