# Research: sources/bpf-next/arch/riscv/kvm/vcpu_sbi_v01.c

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/kvm/vcpu_sbi_v01.c`
- Purpose and integration: implements legacy SBI v0.1 calls spanning console, timer, IPI, shutdown, and remote fences. It keeps compatibility for older guests when `CONFIG_RISCV_SBI_V01` is enabled.
- Key symbols/config/deps/risks: console calls are forwarded; timer/IPI/fence/shutdown are handled in kernel; hart masks can be read indirectly from guest memory through `kvm_riscv_vcpu_unpriv_read()`. Study the legacy calling convention split (`a7` selects extension/function directly) and the trap-redirection path via `retdata->utrap`.
