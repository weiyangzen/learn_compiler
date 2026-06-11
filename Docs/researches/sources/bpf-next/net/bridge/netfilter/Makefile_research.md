# Research: sources/bpf-next/net/bridge/netfilter/Makefile

Source group: `group-004041-8e26d7953114`
Grouped report: `Docs/researches/groups/group-004041-8e26d7953114_research.md`

## `sources/bpf-next/net/bridge/netfilter/Makefile`
Purpose: maps Kconfig symbols to module objects for bridge nftables, conntrack, legacy ebtables core, and all match/target/table extensions.

Important symbols/configuration: `obj-$(CONFIG_...)` lines define the build products; `ebtables.o` is the legacy core, while table modules are `ebtable_*` and extension modules are `ebt_*`; nftables bridge pieces are `nft_meta_bridge.o` and `nft_reject_bridge.o`.

Dependencies and integration: directly mirrors `Kconfig`; determines which units are linked as standalone modules or built-ins and therefore which registration paths can run at boot/module insertion.

Risks: mismatches between Kconfig and Makefile would silently omit functionality; naming conventions matter because runtime module autoloading in the legacy core requests `ebt_<name>` / `ebtable_<name>`.

Study notes: useful as a manifest for matching runtime extension names to source files and autoload behavior in `ebtables.c`.
