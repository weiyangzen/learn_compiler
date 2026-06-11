# Research: sources/bpf-next/net/smc/Kconfig

Source group: `group-004139-6f9252bd517f`
Grouped report: `Docs/researches/groups/group-004139-6f9252bd517f_research.md`

## `sources/bpf-next/net/smc/Kconfig`
Purpose: Kconfig entries for the SMC subsystem, its monitoring interface, and an eBPF handshake hook.

Important symbols/configuration: `config SMC`, `config SMC_DIAG`, and `config SMC_HS_CTRL_BPF`. `SMC` depends on `INET && INFINIBAND && DIBS`; `SMC_DIAG` depends on `SMC`; `SMC_HS_CTRL_BPF` depends on `SMC && BPF_JIT && BPF_SYSCALL` and defaults to `y`.

Dependencies: build-time feature gating for the `net/smc` objects listed in the Makefile, plus kernel config symbols for networking, RDMA, BPF JIT, and syscall exposure.

Integration role: controls whether the SMC socket family, diag tooling support, and handshake eBPF hook code are compiled.

Risks: the help text states behavior but there is no source here showing runtime enforcement. `SMC_HS_CTRL_BPF` defaulting to `y` means the hook code is enabled automatically whenever dependencies are met.

Study notes: the unusual `DIBS` dependency is notable and should be checked elsewhere in the tree when studying full build enablement.
