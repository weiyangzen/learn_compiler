# Research: sources/bpf-next/arch/s390/kvm/pv.c

Source group: `group-000873-bb6fb12a00f1`
Grouped report: `Docs/researches/groups/group-000873-bb6fb12a00f1_research.md`

## `sources/bpf-next/arch/s390/kvm/pv.c`
- Purpose: manages s390 Protected Virtualization (PV) / Ultravisor-backed guest lifecycle, memory conversion, CPU protection, teardown, dump, and cleanup.
- Important symbols: protection-state queries (`kvm_s390_pv_is_protected`, `kvm_s390_pv_cpu_is_protected`); secure-page path (`kvm_s390_pv_make_secure`, `kvm_s390_pv_convert_to_secure`, `kvm_s390_pv_destroy_page`); VM/CPU lifecycle (`kvm_s390_pv_init_vm`, `kvm_s390_pv_deinit_vm`, `kvm_s390_pv_set_aside`, `kvm_s390_pv_deinit_aside_vm`, `kvm_s390_pv_deinit_cleanup_all`, `kvm_s390_pv_create_cpu`, `kvm_s390_pv_destroy_cpu`); import/unpack and dump helpers.
- Dependencies: Ultravisor APIs (`uv_call`, `uv_cmd_nodata`, UV control blocks, `uv_info`), MMU notifier infrastructure, gmap/PV destroy helpers, guest fault-in paths, folio/page APIs, and KVM locks/srcu conventions.
- Integration role: this file is the state machine for turning a normal s390 KVM guest into a protected one, including allocating UV-owned metadata storage, registering MMU cleanup, converting pages to secure storage, creating protected vCPUs, and cleaning up leftovers after asynchronous teardown.
- Risks: failure semantics are intentionally asymmetric. Several error paths intentionally leak memory on “impossible” UV failures because secure memory is no longer safely reclaimable. There is also complex deferred-cleanup state via `set_aside` and `need_cleanup`, plus nuanced rules around exporting shared pages before import-like operations.
- Study notes: read the lifecycle in order: `pv_init_vm` -> `pv_create_cpu` -> page conversion/unpack -> dump/deinit paths. The comments are unusually important here because lock rules and cleanup guarantees are not obvious from code alone.
