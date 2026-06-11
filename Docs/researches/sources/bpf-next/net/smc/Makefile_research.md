# Research: sources/bpf-next/net/smc/Makefile

Source group: `group-004139-6f9252bd517f`
Grouped report: `Docs/researches/groups/group-004139-6f9252bd517f_research.md`

## `sources/bpf-next/net/smc/Makefile`
Purpose: build manifest for SMC objects.

Important symbols/configuration: `obj-$(CONFIG_SMC) += smc.o`, `obj-$(CONFIG_SMC_DIAG) += smc_diag.o`, the `smc-y := ...` object list, conditional additions `smc-$(CONFIG_SYSCTL) += smc_sysctl.o` and `smc-$(CONFIG_SMC_HS_CTRL_BPF) += smc_hs_bpf.o`, plus `ccflags-y += -I$(src)`.

Dependencies: controlled directly by the Kconfig symbols above and by generic `CONFIG_SYSCTL`.

Integration role: defines the composition of the `smc.o` multi-object aggregate and opt-in subfeatures.

Risks: build composition is feature-sensitive; for this subset, the presence of `smc_hs_bpf.o` is entirely gated by `CONFIG_SMC_HS_CTRL_BPF`. The local include path implies internal headers are expected to be referenced with flat names.

Study notes: use this file to scope which implementation units belong to SMC core versus optional diag/sysctl/BPF features.
