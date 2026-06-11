# Research: sources/bpf-next/arch/x86/kernel/cpu/sgx/Makefile

Source group: `group-000927-3e6c7456e045`
Grouped report: `Docs/researches/groups/group-000927-3e6c7456e045_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/sgx/Makefile`
- Purpose: build rules for native SGX and optional KVM-facing vEPC support.
- Important symbols/config: always builds `driver.o`, `encl.o`, `ioctl.o`, `main.o`; `CONFIG_X86_SGX_KVM` adds `virt.o`.
- Dependencies/integration: shows the split between native enclave device support and virtualization support.
- Risks/study notes: useful entry point for understanding which SGX features are always present versus KVM-only.
