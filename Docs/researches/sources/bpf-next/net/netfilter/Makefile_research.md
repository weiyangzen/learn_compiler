# Research: sources/bpf-next/net/netfilter/Makefile

Source group: `group-004103-4efeeab46bdd`
Grouped report: `Docs/researches/groups/group-004103-4efeeab46bdd_research.md`

## `sources/bpf-next/net/netfilter/Makefile`
- Purpose: maps Kconfig symbols to object files and composes multi-object modules for Netfilter core, conntrack/NAT, `nf_tables`, flow tables, Xtables, and `ipset`.
- Important build groupings:
  - `netfilter-objs := core.o nf_log.o nf_queue.o nf_sockopt.o utils.o` builds the core `netfilter.o`.
  - `nf_conntrack-y` and `nf_nat-y` define composite conntrack/NAT modules, with optional BTF-related `*_bpf.o` objects gated by `CONFIG_DEBUG_INFO_BTF{,_MODULES}`.
  - `nf_tables-objs` aggregates core nftables engine pieces plus optional arch/mitigation-specific objects like `nft_set_pipapo_avx2.o` and `nft_ct_fast.o`.
  - `nf_flow_table-objs` groups core, path, offload, XDP, procfs, and optional BTF support.
- Dependencies/integration: this file is the concrete realization of the Kconfig graph. It also shows that `ipset/` and `ipvs/` are delegated as subdirectories, and that `LWTUNNEL` hooks live in Netfilter.
- Risks/constraints:
  - Build outputs vary significantly by architecture (`CONFIG_X86_64`, `!CONFIG_UML`) and debug/BTF settings.
  - Several logical features are split across helper modules; missing one symbol can remove part of a feature path without obvious runtime errors.
  - The presence of `*_bpf.o` sidecars implies BTF-driven integration points that matter for tooling/ABI introspection.
- Study notes: this file is the fastest way to answer “which `.c` files actually back symbol X?” and to spot composite-module boundaries.
