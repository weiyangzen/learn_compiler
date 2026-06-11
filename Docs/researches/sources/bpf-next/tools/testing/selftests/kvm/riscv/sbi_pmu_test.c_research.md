# Research: sources/bpf-next/tools/testing/selftests/kvm/riscv/sbi_pmu_test.c

Source group: `group-004627-2608c4c4fd28`
Grouped report: `Docs/researches/groups/group-004627-2608c4c4fd28_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/riscv/sbi_pmu_test.c`
- Purpose: guest/host selftest for RISC-V SBI PMU support, covering presence probing, counter discovery, event counting, snapshot shared memory, and overflow interrupt handling.
- Key pieces: guest-side PMU helpers wrap `sbi_ecall()` (`start_counter()`, `stop_counter()`, `get_counter_index()`, `read_counter()`); `guest_illegal_exception_handler()` validates that raw CSR access to HW counters traps as expected; snapshot mode uses `snapshot_gva`/`snapshot_gpa` with `SBI_EXT_PMU_SNAPSHOT_SET_SHMEM`; host wrappers (`test_vm_*`) create VMs, install handlers, export globals, and gate tests on SBI/ISA capabilities.
- Dependencies / risks / notes: depends on SBI PMU, SBI version >= 2.0 for snapshot, and `SSCOFPMF` for overflow tests; overflow path is explicitly platform-sensitive and may fail where cycle/instruction overflow is unsupported; global state such as `counter_mask_available`, `ctrinfo_arr`, and `vcpu_shared_irq_count` is reset manually, so test isolation matters.
