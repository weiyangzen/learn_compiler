# Research: sources/bpf-next/arch/riscv/kvm/vcpu_sbi_base.c

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/kvm/vcpu_sbi_base.c`
- Purpose and integration: implements SBI Base extension queries for spec version, implementation identity/version, extension probing, and vendor/arch/impl IDs. This is the mandatory anchor extension in `vcpu_sbi.c`.
- Key symbols/config/deps/risks: `kvm_sbi_ext_base_handler()` uses guest args `a6/a0` and calls `kvm_vcpu_sbi_find_ext()` for `SBI_EXT_BASE_PROBE_EXT`. Experimental/vendor probe requests are intentionally forwarded to userspace, so study how kernel-only probing differs from delegated probing.
