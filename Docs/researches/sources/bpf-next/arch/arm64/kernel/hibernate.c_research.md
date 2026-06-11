# Research: sources/bpf-next/arch/arm64/kernel/hibernate.c

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/hibernate.c`
Purpose: arm64-specific hibernation save/restore orchestration, including image header invariants, safe executable trampoline setup, CPU selection, MTE tag preservation, and EL2 vector handling. Important symbols are `resume_hdr`, `arch_hibernation_header_save()/restore()`, `create_safe_exec_page()`, `swsusp_arch_suspend()`, `swsusp_arch_resume()`, and the `CONFIG_ARM64_MTE` xarray-backed tag save/restore helpers. Dependencies include CPU suspend/resume hooks, crash kernel preservation hooks, transitional page-table builders, MTE helpers, and KVM/EL2 state knowledge. Integration role: it binds generic swsusp flow to arm64 boot/MMU/cache realities and to crashkernel coexistence. Risks include CPU affinity assumptions (`sleep_cpu`), stale EL2 vector state across KASLR, failure cleanup around safe pages/page tables, and large-memory MTE tag bookkeeping costs. Study notes: read header save/restore first, then the suspend path split around `__cpu_suspend_enter()`.
