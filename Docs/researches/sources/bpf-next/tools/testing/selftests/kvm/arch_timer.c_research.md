# Research: sources/bpf-next/tools/testing/selftests/kvm/arch_timer.c

Source group: `group-004622-b4d37d1c2e74`
Grouped report: `Docs/researches/groups/group-004622-b4d37d1c2e74_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/arch_timer.c`
- Purpose: common host-side driver for arch timer IRQ tests across multiple vCPUs, including optional vCPU migration across physical CPUs.
- Important symbols/config: global `test_args`, `vcpus[]`, `vcpu_shared_data[]`, `vcpu_done_map`, `test_vcpu_run()`, `test_vcpu_migration()`, `parse_args()`.
- Dependencies/integration: depends on `timer_test.h` for VM/guest-specific hooks (`test_vm_create()`, `test_vm_cleanup()`) and shared argument layout; uses `ucall_common` for guest completion/assert reporting.
- Integration role: spawns one pthread per vCPU, optionally a migration thread, then waits for guest exits and interprets `UCALL_SYNC/DONE/ABORT`.
- Risks: concurrent migration and completion are synchronized only by a bitmap plus mutex; assumes any guest exit means that vCPU is “done” for the test.
- Study notes: this file is framework glue, not timer logic itself; architecture-specific guest code is in `arm64/arch_timer.c`.
